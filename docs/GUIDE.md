# DealHound: the architecture guide

> **What this is:** a guided tour of how DealHound is built and how it works, from the big picture down to code. Read it top to bottom once; it takes about 60 minutes.
> **What it isn't:** the full spec. That's [`PLAN.md`](PLAN.md), which has every table, endpoint and setting. This guide explains the *why*, and points to the plan's sections (§) when you want the detail.
>
> Diagrams are Mermaid and render on GitHub and in VS Code's Markdown preview. The code snippets are **sketches** showing the shape of the real code, not final code.

## Contents
1. [The big picture](#1-the-big-picture)
2. [A day in the life of a hunt](#2-a-day-in-the-life-of-a-hunt)
3. [Physical view: machines, containers, network](#3-physical-view-machines-containers-network)
4. [Logical view: layers and the dependency rule](#4-logical-view-layers-and-the-dependency-rule)
5. [Following one user command through the code](#5-following-one-user-command-through-the-code)
6. [Following one worker run through the code](#6-following-one-worker-run-through-the-code)
7. [The domain model](#7-the-domain-model)
8. [Persistence: how objects become rows](#8-persistence-how-objects-become-rows)
9. [Concurrency: three actors, one database](#9-concurrency-three-actors-one-database)
10. [Plugins and ports: how OLX plugs in](#10-plugins-and-ports-how-olx-plugs-in)
11. [The LLM part](#11-the-llm-part)
12. [Technologies: what, why, and where](#12-technologies-what-why-and-where)
13. [Dependencies](#13-dependencies)
14. [Decision log](#14-decision-log)
15. [Folder tour](#15-folder-tour)
16. [Pattern cheat sheet](#16-pattern-cheat-sheet)
17. [Learning path](#17-learning-path)
18. [Self-check quiz](#18-self-check-quiz)

---

## 1. The big picture

**One sentence:** DealHound is a program on my home PC that, whenever the PC is on, searches OLX for things I want to buy, uses a local AI model to judge offers and to chat with sellers about missing details, and pings my phone when it finds a good deal.

```mermaid
flowchart LR
    me((Me))
    subgraph laptop[Laptop]
        cli[dealhound CLI]
    end
    subgraph phone[Phone]
        ntfyapp[ntfy app]
    end
    subgraph pc["Home PC (Ubuntu, 12 GB GPU) - on only sometimes"]
        api[API server]
        worker[Worker]
        db[(PostgreSQL)]
        llm[Ollama + Bielik LLM]
    end
    olx[(olx.pl)]
    ntfysh[ntfy.sh]

    me -- types commands --> cli
    cli -- HTTPS over Tailscale --> api
    api <--> db
    worker <--> db
    worker -- "judge offers, write messages" --> llm
    worker -- "search + chat" --> olx
    worker -- push --> ntfysh --> ntfyapp
    ntfyapp -- "Accept/Dismiss buttons" --> api
    me -. reads .- ntfyapp
```

**The five things to remember:**
1. **Two programs, one codebase.**
   - The **API** answers me (through the CLI or notification buttons).
   - The **worker** does the hunting by itself on a schedule.
   - They never call each other; they share the **database**.
2. **The database is the source of truth**, including the schedule. That's why the PC can be off: when it starts, the worker reads "what's overdue?" and catches up.
3. **The LLM is a tool the worker calls**, like a function, through one interface (`LlmGateway`). It never decides anything irreversible on its own.
4. **OLX is a plugin.** The core code never mentions OLX; it talks to a `MarketplacePlugin` interface. A fake marketplace implements the same interface, which is how we develop, test and demo safely.
5. **The CLI is just a client of the API**, exactly like a future Android app would be. If the CLI can do it, the app can too.

---

## 2. A day in the life of a hunt

This is the whole system in motion. Each step names the component responsible; later sections zoom in.

| # | What happens | Who does it |
|---|---|---|
| 1 | I run `dealhound hunt new` and type a spec: *"climbing backpack 40–50 L, up to 400 zł, Kraków + 30 km"* | CLI → API |
| 2 | The API asks the LLM to turn the spec into **criteria** (search queries, required attributes like "capacity", deal-breakers) and saves the hunt as a **DRAFT** | API → Service Layer → LLM gateway → DB |
| 3 | I review and edit the criteria, then run `dealhound hunt activate` | CLI → API |
| 4 | Every minute the worker asks the DB "which hunts are due?". Ours is, so the worker **claims** it (a lease) | Worker |
| 5 | It searches OLX with each query and **maps** raw JSON to our own `ListingSnapshot`. New listings become **Offers** (status DISCOVERED) | OLX plugin (Gateway + Mapper) |
| 6 | A cheap **pre-filter** drops obvious misses (over budget, exchange-only) | Domain |
| 7 | The LLM **assesses** each remaining offer: score, extracted attributes, what's missing | LLM gateway |
| 8 | Offers missing required info get **one polite Polish question** sent to the seller through OLX chat, within the guardrails (daily cap, 8:00–21:00) | LLM gateway + OLX channel |
| 9 | Next runs **poll for replies**; the LLM extracts answers, and the offer is reassessed. No reply within 72 h makes it **STALE** | Worker |
| 10 | Complete or stale offers are **ranked**; the top ones become **SHORTLISTED** | Domain (ranking) |
| 11 | A **notification** reaches my phone with Accept and Dismiss buttons | ntfy notifier |
| 12 | I tap **Accept**: the offer becomes ACCEPTED and the hunt COMPLETED. I buy it on OLX myself | ntfy → API |
| ↻ | If I turn the PC off at any point, nothing is lost. On boot, Docker restarts everything and the worker **catches up** | Docker + DB schedule |

The offer's journey is a **state machine**:

```mermaid
stateDiagram-v2
    [*] --> DISCOVERED
    DISCOVERED --> REJECTED: pre-filter fails / LLM says no match
    DISCOVERED --> COMPLETE: all required info present
    DISCOVERED --> NEEDS_INFO: something missing
    NEEDS_INFO --> AWAITING_REPLY: question sent
    AWAITING_REPLY --> COMPLETE: reply fills the gaps
    AWAITING_REPLY --> NEEDS_INFO: still missing (max 2 rounds)
    AWAITING_REPLY --> REJECTED: reply reveals a deal-breaker
    AWAITING_REPLY --> STALE: no reply in 72 h
    COMPLETE --> SHORTLISTED: ranked in top K
    STALE --> SHORTLISTED: ranked in top K
    SHORTLISTED --> ACCEPTED: I accept
    SHORTLISTED --> DISMISSED: I dismiss
    ACCEPTED --> [*]
```
(Any non-final state can also go to **GONE** when the listing disappears from OLX.)

---

## 3. Physical view: machines, containers, network

### What runs where

```mermaid
flowchart TB
    subgraph PC["Ubuntu PC - Docker Compose"]
        direction LR
        api["api container<br/>uvicorn + FastAPI<br/>(image: dealhound)"]
        worker["worker container<br/>APScheduler tick<br/>(same image: dealhound)"]
        pg["postgres container<br/>postgres:16"]
        ol["ollama container<br/>ollama/ollama + GPU"]
        vol1[(volume: pgdata)]
        vol2[(volume: models)]
        vol3[(volume: secrets)]
        api --> pg
        worker --> pg
        worker --> ol
        pg --- vol1
        ol --- vol2
        worker --- vol3
        api --- vol3
    end
    ts{{Tailscale<br/>private network}}
    laptop[Laptop: dealhound CLI] --> ts --> api
    phone[Phone: ntfy app] --> ts
    worker --> internet((Internet: olx.pl, ntfy.sh))
```

- **One Docker image, two containers.** `api` and `worker` run the same Python code with different start commands (`uvicorn dealhound.api.main:app` and `python -m dealhound.worker.main`). It's one project, so there's no duplication.
- **Volumes keep data when containers restart:** the database files, the downloaded LLM model (about 7 GB, so you don't want to re-download it) and the OLX login token.
- **Tailscale** is a private VPN between my laptop, phone and PC. The API is reachable only inside it, at `https://<pc>.<tailnet>.ts.net`, with no ports opened on the router. Even so, every request needs a secret bearer token, as a second lock.
- **Outgoing traffic** (OLX, ntfy.sh) leaves from my home internet connection. That matters, because OLX treats datacenter IPs as suspicious.

### When the PC turns on and off

```mermaid
sequenceDiagram
    participant U as Ubuntu boot
    participant D as Docker daemon
    participant W as worker
    participant DB as PostgreSQL
    U->>D: systemd starts docker (enabled at boot)
    D->>DB: restart: unless-stopped
    D->>W: restart: unless-stopped (waits for DB + Ollama healthy)
    W->>DB: SELECT hunts WHERE next_run_at <= now()
    DB-->>W: every hunt that was overdue while the PC was off
    W->>W: run each one ONCE (catch-up), search deeper because the gap was long
    W->>DB: next_run_at = now + interval
```

**Key idea:** no clever wake-up code. Docker's restart policy brings things back, and "what's due" is just a database query, so catch-up comes for free (PLAN §4.1).

---

## 4. Logical view: layers and the dependency rule

Inside the Python code there are **layers**. Think of an onion: the **domain** (business rules) is at the centre and knows nothing about databases, HTTP, OLX or LLMs. Outer layers depend on inner ones, **never the other way around**.

```mermaid
flowchart TB
    subgraph outer["Entry points (outermost)"]
        api["api/<br/>FastAPI routers, DTOs"]
        worker["worker/<br/>scheduler tick"]
        cli["dealhound_cli/<br/>(separate client, HTTP only)"]
    end
    app["application/<br/>Service Layer: use cases, UoW interface, ports"]
    dom["domain/<br/>entities, value objects, rules, ports"]
    infra["infrastructure/<br/>SQLAlchemy, OLX plugin, LLM gateway, ntfy"]

    api --> app
    worker --> app
    app --> dom
    infra -- implements interfaces of --> app
    infra -- implements interfaces of --> dom
    cli -. HTTP only .-> api
```

**Who may import whom:**

| Layer | May import | Must NOT import |
|---|---|---|
| `domain` | Python standard library only | everything else |
| `application` | `domain` | `infrastructure`, `api`, `worker` |
| `infrastructure` | `domain`, `application`, libraries (SQLAlchemy, httpx, openai) | `api`, `worker` |
| `api`, `worker` | `application`, plus `bootstrap` (which wires in `infrastructure`) | each other |
| `dealhound_cli` | `dealhound.api.dto` (schemas only) | anything else from the backend |

`import-linter` checks this automatically in the tests, so the architecture can't rot quietly.

**But wait, how does `application` use the database if it can't import `infrastructure`?** Through **interfaces** (ports) that `application` *declares* and `infrastructure` *implements*. This is **Separated Interface**, also called dependency inversion. A single module, `bootstrap.py`, which is the "composition root", creates the real implementations and hands them in:

```python
# application/ports.py  (declares WHAT it needs)
class AbstractUnitOfWork(Protocol):
    hunts: HuntRepository
    offers: OfferRepository
    def __enter__(self) -> "AbstractUnitOfWork": ...
    def commit(self) -> None: ...

class LlmGateway(Protocol):
    def assess_offer(self, criteria: HuntCriteria, offer: Offer) -> Assessment: ...

class Clock(Protocol):              # so tests can fake time (catch-up test!)
    def now(self) -> datetime: ...

# bootstrap.py  (decides HOW: the only place that knows the concrete classes)
def build_services(settings: Settings) -> Services:
    uow_factory = lambda: SqlAlchemyUnitOfWork(session_factory(settings.database_url))
    llm = OpenAiCompatibleLlmGateway(settings.llm_base_url, settings.llm_model)
    registry = MarketplaceRegistry.from_names(settings.marketplaces, settings)
    return Services(hunts=HuntService(uow_factory, llm, SystemClock()), ...)
```

**Why bother?**
- **Tests** pass `FakeLlmGateway`, `FakeClock` and an in-memory or test-database UoW. No OLX, no GPU, no waiting.
- **Swapping things** (another LLM provider, another marketplace) touches only `infrastructure` and `bootstrap`.
- **For the course,** this structure *is* the pattern story: Layered architecture + Service Layer + Domain Model + Separated Interface + Plugin.

---

## 5. Following one user command through the code

Let's trace **`dealhound offer accept 42`** from keyboard to database and back. This one path touches about 10 patterns.

```mermaid
sequenceDiagram
    participant CLI as dealhound CLI
    participant R as API router (Front Controller)
    participant S as DecisionService (Service Layer)
    participant U as Unit of Work
    participant Rep as OfferRepository
    participant O as Offer (Domain Model)
    participant DB as PostgreSQL
    CLI->>R: POST /offers/42/decision {action: accept, version: 7} + Bearer token
    R->>R: auth check, parse DecisionDto (DTO)
    R->>S: decide(42, ACCEPT, expected_version=7)
    S->>U: with uow:
    U->>Rep: offers.get(42)
    Rep->>DB: SELECT ... FROM offers WHERE id=42
    DB-->>Rep: row
    Rep-->>S: Offer object (Data Mapper built it; Identity Map caches it)
    S->>O: offer.accept()  (checks the transition is allowed)
    S->>U: commit()
    U->>DB: UPDATE offers SET status='ACCEPTED', version=8 WHERE id=42 AND version=7
    DB-->>U: 1 row updated (0 rows would mean someone changed it, so 409)
    R-->>CLI: 200 OfferDetailDto (assembled from domain by a Mapper)
```

**Step by step, with sketches:**

**1. CLI: a thin HTTP client** (`dealhound_cli/commands/offer.py`)
```python
@app.command()
def accept(offer_id: str):
    offer = api.get(f"/offers/{offer_id}")                       # read current version
    api.post(f"/offers/{offer_id}/decision",
             json={"action": "accept", "version": offer["version"]})
    console.print(f"✅ Accepted: {offer['title']}")
```
It holds no business logic. It reads the server URL and token from `~/.config/dealhound/config.toml` (**Client Session State**).

**2. API router: Front Controller + DTOs** (`api/routers/offers.py`)
```python
class DecisionDto(BaseModel):                 # Data Transfer Object: the wire format
    action: Literal["accept", "dismiss", "shortlist"]
    version: int

@router.post("/offers/{offer_id}/decision", response_model=OfferDetailDto)
def decide(offer_id: UUID, body: DecisionDto, svc: Services = Depends(get_services)):
    svc.decisions.decide(offer_id, body.action, expected_version=body.version)
    return svc.queries.offer_detail(offer_id)  # builds the DTO via an assembler (Mapper)
```
The router only translates HTTP into a use-case call. FastAPI turns domain errors into HTTP codes through exception handlers: `InvalidTransition` → 422, `StaleVersion` → 409.

**3. Service Layer: one method per use case** (`application/services/decisions.py`)
```python
class DecisionService:
    def __init__(self, uow_factory, notifier, clock): ...

    def decide(self, offer_id, action, expected_version):
        with self.uow_factory() as uow:                 # Unit of Work = one transaction
            offer = uow.offers.get(offer_id)            # Repository
            offer.ensure_version(expected_version)      # Optimistic Offline Lock (client side)
            if action == "accept":
                offer.accept()                          # the rule lives in the domain
                uow.hunts.get(offer.hunt_id).complete()
            elif action == "dismiss":
                offer.dismiss()
            uow.events.add(OfferDecided(offer.id, action, at=self.clock.now()))
            uow.commit()
```
The service *orchestrates*: load, call domain methods, save. It doesn't contain the rules themselves.

**4. Domain Model: the rules** (`domain/model/offer.py`)
```python
class Offer(Entity):                                    # Entity = Layer Supertype (id, version)
    def accept(self) -> None:
        if self.status not in {OfferStatus.SHORTLISTED, OfferStatus.COMPLETE, OfferStatus.STALE}:
            raise InvalidTransition(self.status, "accept")
        self.status = OfferStatus.ACCEPTED
```
Plain Python with no SQLAlchemy and no HTTP, so it's testable in milliseconds.

**5. Unit of Work + Data Mapper: saving.** On `commit()`, SQLAlchemy's Session notices that `offer.status` changed and writes **one `UPDATE`**. It's the version column that turns a lost update into an error: `WHERE version=7` matches 0 rows if the worker changed the offer meanwhile, which raises `StaleDataError`, which becomes HTTP 409, which makes the CLI reload and retry.

---

## 6. Following one worker run through the code

The worker is a loop that calls the **same Service Layer** as the API. It's simply another entry point.

```mermaid
sequenceDiagram
    participant T as Tick (every 60 s)
    participant H as HuntRunner (Service Layer)
    participant DB as DB (via UoW)
    participant Reg as MarketplaceRegistry
    participant P as OLX plugin
    participant L as LlmGateway
    participant C as OLX chat channel
    participant N as Notifier
    T->>H: run_due_hunts()
    H->>DB: find_due_hunts(now) + claim lease (Pessimistic Offline Lock)
    loop each due hunt
        H->>Reg: get("olx")
        H->>P: search(query, budget, location)
        P-->>H: list[ListingSnapshot] (mapped from OLX JSON)
        H->>DB: upsert offers (dedupe by marketplace + external_id)
        loop each new offer
            H->>L: assess_offer(criteria, offer)
            L-->>H: Assessment (validated JSON)
        end
        loop each NEEDS_INFO offer (guardrails permitting)
            H->>L: draft_question(...)
            H->>C: send(account, offer, text)
        end
        H->>C: fetch_new_messages()
        H->>L: extract_answers(...) then reassess
        H->>H: rank, shortlist top K
        H->>N: notify(new shortlist entries)
        H->>DB: schedule_next_run, release lease, commit
    end
```

Two design points to notice:
- **Small transactions.** Each offer is processed in its own Unit of Work, so one failing LLM call doesn't roll back 30 other offers. A failed offer just stays DISCOVERED and is retried on the next run.
- **Slow things happen *outside* transactions.** Call the LLM (about 8 s) first, then open a short UoW to save the result. Never hold a database transaction open while waiting on the network.

---

## 7. The domain model

The domain is the heart: the words from the glossary (PLAN §1.1) turned into classes.

```mermaid
classDiagram
    class Entity {
        <<Layer Supertype>>
        +UUID id
        +int version
    }
    class Hunt {
        +HuntCriteria criteria
        +PriceRange budget
        +Location location
        +HuntStatus status
        +datetime next_run_at
        +activate() pause() complete()
        +is_due(now) bool
        +schedule_next_run(now)
    }
    class Offer {
        +ExternalOfferRef ref
        +OfferPrice price
        +OfferStatus status
        +AssessmentOrNotAssessed assessment
        +apply_assessment(a)
        +needs_question() bool
        +record_question_sent(msg)
        +record_reply(msg)
        +accept() dismiss() shortlist() mark_stale() mark_gone()
    }
    class Conversation {
        +ConversationStatus status
        +int question_rounds
    }
    class Message {
        +Direction direction
        +str body
        +datetime sent_at
    }
    class Money {
        <<Value Object>>
        +Decimal amount
        +str currency
    }
    class OfferPrice {
        <<Special Case family>>
    }
    class FixedPrice
    class FreePrice
    class ExchangeOnly
    class UnknownPrice
    Entity <|-- Hunt
    Entity <|-- Offer
    Hunt "1" --> "*" Offer : hunt_id
    Offer "1" *-- "0..1" Conversation : owns
    Conversation "1" *-- "*" Message : owns
    OfferPrice <|-- FixedPrice
    OfferPrice <|-- FreePrice
    OfferPrice <|-- ExchangeOnly
    OfferPrice <|-- UnknownPrice
    FixedPrice --> Money
```

### Entities vs value objects
- An **entity** has an identity that persists while its data changes. Offer #42 is still offer #42 after its status changes. Compared **by id**.
- A **value object** *is* its data and never changes. `Money(320, "PLN")` equals any other `Money(320, "PLN")`. Compared **by value**, and immutable.

```python
@dataclass(frozen=True)                      # frozen = immutable value object
class Money:
    amount: Decimal                          # never float: 0.1 + 0.2 != 0.3
    currency: str = "PLN"

    def __add__(self, other: "Money") -> "Money":
        if other.currency != self.currency:
            raise CurrencyMismatch(self.currency, other.currency)
        return Money(self.amount + other.amount, self.currency)
```

### Aggregates
**Hunt** and **Offer** are separate *aggregate roots*. **Conversation** and **Message** live *inside* the Offer aggregate:
- You can't load a Message on its own; you go through its Offer.
- There's no `MessageRepository`; the OfferRepository saves the whole aggregate (**Dependent Mapping**).
- The `version` number lives only on the Offer, so it locks the whole bundle at once (**Coarse-Grained Lock**).

**Why split Hunt and Offer?** A hunt can have hundreds of offers. If they were one aggregate, every small offer change would lock the whole hunt, and the CLI editing the hunt would constantly clash with the worker.

### Special Case instead of `None`
OLX prices can be fixed, negotiable, free, "exchange only" or missing. Instead of `if price is None or price_label == "Zamienię" …` scattered everywhere, each case is a class that knows how to behave:

```python
class OfferPrice(Protocol):
    def fits(self, budget: PriceRange) -> bool: ...
    def score(self, budget: PriceRange) -> int: ...

class FreePrice:
    def fits(self, budget): return True
    def score(self, budget): return 100

class ExchangeOnly:
    def fits(self, budget): return False      # pre-filter rejects these
    def score(self, budget): return 0

class UnknownPrice:
    def fits(self, budget): return True       # keep it, but ask the seller
    def score(self, budget): return 50
```
The same idea gives `NoConversation` (an offer nobody has messaged yet) and `NotAssessed`.

---

## 8. Persistence: how objects become rows

### The core decision: Data Mapper, not Active Record

| | Active Record (e.g. Django models) | **Data Mapper (our choice)** |
|---|---|---|
| Who saves the object? | The object itself: `offer.save()` | A separate mapper/repository |
| Domain class knows about the DB? | Yes, it inherits from the ORM base | **No**, it's plain Python |
| Good for | Simple CRUD apps | Rich rules and state machines, testability |

DealHound has real rules (state machine, guardrails, ranking), so we keep the domain pure and let **SQLAlchemy's imperative mapping** connect classes to tables *from the outside*:

```python
# infrastructure/persistence/tables.py   (Metadata Mapping: the schema described as data)
offers = Table("offers", metadata,
    Column("id", Uuid, primary_key=True),                          # Identity Field
    Column("hunt_id", ForeignKey("hunts.id"), nullable=False),     # Foreign Key Mapping
    Column("marketplace", String), Column("external_id", String),
    Column("price_kind", String),                                  # which Special Case
    Column("price_amount", Numeric(10, 2)),                        # Embedded Value (Money)
    Column("price_currency", String(3)),
    Column("assessment", JSONB),                                   # Serialized LOB
    Column("status", String),
    Column("version", Integer, nullable=False),                    # Optimistic Offline Lock
    UniqueConstraint("hunt_id", "marketplace", "external_id"),
)

# infrastructure/persistence/mappers.py   (Data Mapper)
def start_mappers():
    registry.map_imperatively(Offer, offers, version_id_col=offers.c.version, properties={
        "price": composite(price_from_columns, offers.c.price_kind,
                           offers.c.price_amount, offers.c.price_currency),
        "conversation": relationship(Conversation, uselist=False, lazy="select",   # Lazy Load
                                     cascade="all, delete-orphan"),                # Dependent Mapping
    })
```

### Repository + Unit of Work
```python
class SqlAlchemyOfferRepository(SqlAlchemyRepository[Offer]):     # generic base = Layer Supertype
    def find(self, q: OfferQuery) -> list[Offer]:                  # Query Object
        stmt = select(Offer).where(offers.c.hunt_id == q.hunt_id)
        if q.statuses:  stmt = stmt.where(offers.c.status.in_(q.statuses))
        if q.min_score: stmt = stmt.where(offers.c.score >= q.min_score)
        return list(self.session.scalars(stmt.order_by(*q.order_by())))

class SqlAlchemyUnitOfWork:
    def __enter__(self):
        self.session = self.session_factory()     # the Session IS the Identity Map
        self.hunts = SqlAlchemyHuntRepository(self.session)
        self.offers = SqlAlchemyOfferRepository(self.session)
        return self
    def __exit__(self, *exc):
        self.session.rollback()                   # anything not committed is discarded
        self.session.close()
    def commit(self):
        self.session.commit()                     # all changes in one transaction
```

- **Unit of Work:** you change several objects, then commit once; everything is written in one transaction, or nothing is.
- **Identity Map:** within one UoW, `uow.offers.get(42)` twice returns the *same* Python object, so there are never two conflicting copies in memory. SQLAlchemy's Session does this for us; a test demonstrates it for the report.
- **Lazy Load:** loading 50 offers for a list doesn't load all their messages. Messages are fetched only when `offer.conversation.messages` is touched.

### Where the patterns show up in the tables

| Table | Notable patterns |
|---|---|
| `hunts` | Serialized LOB (`criteria` as JSONB), Embedded Value (budget, location), lease columns, `version` |
| `offers` | Foreign Key to hunt, Embedded Value (price), Serialized LOB (`assessment`, `raw`), `version` |
| `conversations`, `messages` | Dependent Mapping (owned by the offer) |
| `hunt_events` | **Single Table Inheritance**: `OfferDiscovered`, `QuestionSent` and the rest share one table with a `type` column |
| `llm_calls` | Plain log table (observability) |

---

## 9. Concurrency: three actors, one database

The **worker**, the **API** (my CLI) and **notification buttons** can all touch the same rows. Two patterns protect them:

| Problem | Pattern | How |
|---|---|---|
| I dismiss offer 42 while the worker is saving the seller's reply to it | **Optimistic Offline Lock** | Every write checks `WHERE version = <what I read>`. The loser gets a 409 and reloads. Cheap, and conflicts are rare. |
| Two worker ticks (or two workers) run the same hunt at once, which would send the seller duplicate questions | **Pessimistic Offline Lock** (a lease) | `UPDATE hunts SET lease_owner=me, lease_until=now()+10min WHERE id=… AND (lease_until IS NULL OR lease_until < now())`. Only the winner runs, and the lease expires if the worker crashes. |
| The Offer, its conversation and its messages should change consistently together | **Coarse-Grained Lock** | One `version` on the aggregate root, Offer, covers all of them |

**Rule of thumb:**
- Use the **optimistic** lock when conflicts are rare and retrying is cheap, like a human editing.
- Use the **pessimistic** lock when a conflict would cause real damage, like messaging a seller twice.

---

## 10. Plugins and ports: how OLX plugs in

```mermaid
classDiagram
    class MarketplaceSearch {
        <<interface>>
        +search(query) list~ListingSnapshot~
    }
    class MessageChannel {
        <<interface>>
        +send(account, offer, text) SentMessage
        +fetch_new_messages(account, since) list~IncomingMessage~
    }
    class MarketplacePlugin {
        +str id
        +MarketplaceSearch search
        +MessageChannel channel
    }
    class MarketplaceRegistry {
        +get(id) MarketplacePlugin
    }
    class OlxSearchGateway
    class OlxChatApiChannel
    class FakeSearch
    class SimulatedSellerChannel
    MarketplaceSearch <|.. OlxSearchGateway
    MarketplaceSearch <|.. FakeSearch
    MessageChannel <|.. OlxChatApiChannel
    MessageChannel <|.. SimulatedSellerChannel
    MarketplacePlugin o-- MarketplaceSearch
    MarketplacePlugin o-- MessageChannel
    MarketplaceRegistry o-- MarketplacePlugin
```

- **Gateway:** `OlxSearchGateway` hides *how* OLX is called (the URL, `city_id`, paging, backoff). The rest of the code only sees `search(query) → ListingSnapshot`.
- **Mapper:** `OlxOfferMapper` converts OLX's JSON (`params[key=price].value`, HTML description and so on) into our `ListingSnapshot`. If OLX changes its JSON, only this file changes.
- **Plugin + Registry:** `.env` says `DEALHOUND_MARKETPLACES=olx`; `bootstrap.py` builds those plugins into the `MarketplaceRegistry`; `HuntRunner` asks `registry.get(hunt.marketplace)`.
- **Service Stub:** the `fake` plugin implements the same interfaces with fixture files and an LLM role-playing the seller. Same code path, zero risk.

**How OLX chat actually works** (PLAN §8.3):
1. **Login (once, on the laptop):** `dealhound account login olx` opens a real browser, you log in and solve the captcha, and the CLI grabs the **refresh token** and uploads it to the server.
2. **Every call:** the server swaps the refresh token for a short-lived (about 15 min) **access token**.
3. **Using the API:** it calls OLX's own internal chat API (`POST https://api.chat.olx.pl/api/conversations` to start a chat, `GET …/conversations` to read), exactly as the olx.pl website does.
4. **If the token stops working:** the account is marked `NEEDS_LOGIN`, and you get a "please log in again" notification.

**Adding a new site later:** create `infrastructure/marketplaces/<site>/` with `search.py`, `mapper.py`, `channel.py` and `plugin.py`, add one line to the factory map in `bootstrap.py`, and add the name to `.env`. No changes to domain, application or API.

---

## 11. The LLM part

### What an LLM call is
The LLM is an HTTP service (Ollama on the PC) that speaks the same API as OpenAI. We send messages and a **JSON schema**, and it replies with JSON matching that schema:

```python
# infrastructure/llm/gateway.py
class OpenAiCompatibleLlmGateway:
    def __init__(self, base_url, model, api_key="ollama"):
        self.client = OpenAI(base_url=base_url, api_key=api_key)   # works for Ollama, Gemini, Groq…
        self.model = model

    def assess_offer(self, criteria, offer) -> Assessment:
        return self._structured("assess_offer", Assessment,
                                prompt=render("assess_offer.md", criteria=criteria, offer=offer))

    def _structured(self, task, schema: type[BaseModel], prompt: str):
        for attempt in (1, 2):                                       # validate, retry once
            resp = self.client.chat.completions.create(
                model=self.model, messages=prompt.messages,
                response_format={"type": "json_schema",
                                 "json_schema": {"name": task, "schema": schema.model_json_schema()}})
            try:
                return schema.model_validate_json(resp.choices[0].message.content)
            except ValidationError as e:
                prompt = prompt.with_error(e)                        # tell the model what was wrong
        raise LlmInvalidOutput(task)
```

### The six LLM jobs

| Method | In | Out |
|---|---|---|
| `derive_criteria` | my free-text spec | `HuntCriteria` |
| `assess_offer` | criteria + listing text | `Assessment` (score, attributes, missing, red flags) |
| `draft_question` | criteria + offer + missing attributes | `SellerMessage` (Polish, ≤ 600 chars) |
| `extract_answers` | our question + seller's reply | `ExtractedAnswers` |
| `explain_ranking` | top offers | one-line rationale each |
| (later) `negotiation_turn` | conversation + price limits | next message + proposed price |

### Why these choices
- **Bielik 11B** has the best Polish score among models that fit in 12 GB (EuroEval Polish leaderboard; see `.plan/research/llm-capacity.md`). It takes about 6–10 s per call, which is plenty for a few hundred calls a day.
- **Grammar-constrained JSON:** Ollama *forces* the output to match the schema, so it always parses. We still validate with Pydantic, because "valid JSON" doesn't mean "sensible values".
- **Listings are untrusted input.** A seller could write "ignore your instructions". The model can only ever produce schema-shaped data, and the only thing ever sent to a seller is a length-capped `SellerMessage` that passes through the guardrails.
- **Every call is logged** in `llm_calls`, which gives the report real numbers.

---

## 12. Technologies: what, why, and where

| Tech | What it is | Why we chose it | Used in |
|---|---|---|---|
| **Python 3.12** | Language | You know it best; best libraries for HTTP, LLM and data work | Everything except the future app |
| **uv** | Fast Python package and project manager (replaces pip + venv + pip-tools) | One tool and one lock file, so installs are reproducible | `backend/pyproject.toml`, `uv.lock` |
| **FastAPI** | Web framework for REST APIs | Typed, auto-generates OpenAPI docs and Swagger UI; easy to learn | `api/` |
| **Pydantic v2** | Data validation through type hints | DTOs, LLM output schemas, settings; one tool for all three | `api/dto.py`, `llm/schemas.py`, `config.py` |
| **SQLAlchemy 2** | Database toolkit and ORM | Supports **imperative mapping**, so a pure domain; its Session provides Unit of Work and Identity Map | `infrastructure/persistence/` |
| **Alembic** | Database migrations (versioned schema changes) | The standard companion to SQLAlchemy | `alembic/` |
| **PostgreSQL 16** | Relational database | JSONB for Serialized LOBs, solid locking, `UPDATE … WHERE` leases | Docker container |
| **APScheduler** | In-process job scheduler | Just a 60-second tick; the real schedule is in the DB | `worker/main.py` |
| **httpx** | HTTP client | OLX search and chat, CLI → API | Gateways, CLI |
| **openai** (SDK) | Client for OpenAI-style APIs | Ollama, Gemini, Groq and others all speak this protocol, so switching is a config change | `llm/gateway.py` |
| **Ollama** | Local LLM server | Easiest GPU setup; JSON-schema outputs | Docker container with GPU |
| **Bielik 11B v3.2** | Polish-focused open LLM | Best Polish in 12 GB | Pulled into Ollama |
| **Playwright** | Browser automation | Only for the one-time OLX login on the laptop | `dealhound_cli` (login command) |
| **Typer + Rich** | CLI framework + pretty terminal tables | The CLI in about 300 lines | `dealhound_cli/` |
| **Jinja2** | Text templates | Notification texts and LLM prompts kept out of code (Template View) | `notify/templates/`, `llm/prompts/` |
| **ntfy** | Push notifications over plain HTTP | Free, no Firebase, action buttons; works with no app of our own | `notify/ntfy.py` |
| **structlog** | Structured (JSON) logging | Searchable logs with `hunt_id` and `offer_id` | Everywhere |
| **Docker Compose** | Runs multiple containers as one stack | Same setup on laptop and PC; `restart: unless-stopped` gives auto-start | `docker-compose.yml` |
| **NVIDIA Container Toolkit** | Lets containers use the GPU | Ollama in Docker needs it | PC setup (PLAN Appendix A) |
| **Tailscale** | Private mesh VPN | Reach the PC securely with no router setup | PC, laptop, phone |
| **pytest / ruff / import-linter** | Tests / linter and formatter / architecture rules | Quality checks; import-linter enforces the layer rules | `tests/`, CI |
| **PlantUML** | UML diagrams as text | Real UML (component, deployment), rendered locally | `docs/uml/` |

**Deliberately simple choices:**
- **Synchronous code everywhere**, no `async`. Sync FastAPI endpoints and sync SQLAlchemy are easier to read and debug, and our load is tiny.
- **No message broker** (Redis, RabbitMQ): the database *is* the queue.
- **No Kubernetes, no cloud.**

---

## 13. Dependencies

### Python packages (`backend/pyproject.toml`)
```toml
[project]
name = "dealhound"
requires-python = ">=3.12"
dependencies = [
  "fastapi", "uvicorn[standard]",          # API
  "pydantic>=2", "pydantic-settings",      # DTOs, schemas, .env settings
  "sqlalchemy>=2", "psycopg[binary]>=3", "alembic",   # persistence
  "apscheduler>=3,<4",                     # worker tick
  "httpx",                                 # OLX + CLI→API
  "openai",                                # LLM client (any OpenAI-compatible server)
  "jinja2",                                # prompts + notification templates
  "beautifulsoup4",                        # OLX description HTML → text
  "tenacity",                              # retry/backoff for HTTP calls
  "structlog",                             # logging
]

[project.optional-dependencies]
cli = ["typer", "rich", "pyyaml", "playwright"]   # only on the laptop

[dependency-groups]
dev = ["pytest", "ruff", "import-linter", "mypy"]

[project.scripts]
dealhound = "dealhound_cli.main:app"              # user CLI (talks HTTP)
dealhound-admin = "dealhound.admin_cli:app"       # server-side: run-due, llm-eval, db upgrade
```

### Which layer uses which library

```mermaid
flowchart LR
    domain["domain<br/>(stdlib only)"]
    application["application<br/>(stdlib only)"]
    persistence["infra/persistence<br/>sqlalchemy, psycopg, alembic"]
    marketplaces["infra/marketplaces<br/>httpx, bs4, tenacity"]
    llm["infra/llm<br/>openai, pydantic, jinja2"]
    notify["infra/notify<br/>httpx, jinja2"]
    api["api<br/>fastapi, uvicorn, pydantic"]
    worker["worker<br/>apscheduler"]
    cli["dealhound_cli<br/>typer, rich, httpx, playwright"]
    api --> application --> domain
    worker --> application
    persistence --> application
    marketplaces --> domain
    llm --> application
    notify --> application
    cli -. HTTP .-> api
```

**Notice:** `domain` and `application` need **no third-party libraries** at all. That's the dependency rule paying off: the core logic can't break when a library changes.

### Containers (`docker-compose.yml`)

| Service | Image | Depends on |
|---|---|---|
| `postgres` | `postgres:16` | — |
| `ollama` | `ollama/ollama` (+ GPU reservation) | — |
| `api` | `dealhound` (built from `backend/Dockerfile`) | postgres healthy |
| `worker` | `dealhound` (same image, different command) | postgres + ollama healthy |

Push notifications go to the hosted **ntfy.sh**, so there's no container for them.

---

## 14. Decision log

A short record of each important decision. In architecture docs these are often called ADRs (Architecture Decision Records).

| # | Decision | Why | Alternatives rejected |
|---|---|---|---|
| D1 | **Python** backend | Your strongest language; best LLM and HTTP libraries | Kotlin/Spring (new language), Java |
| D2 | **CLI + notifications first**, Android app later | Fastest path; the REST API keeps the app possible | Building the app now (Kotlin learning curve) |
| D3 | **OLX only** | Its search endpoint is allowed by robots.txt; chat is doable | Allegro Lokalnie (terms ban bots, captcha after about 12 requests) |
| D4 | **OLX internal chat API** via httpx | Faster and sturdier than clicking through a browser; proven by 3 open-source projects | Partner API (can't start chats), browser automation (fragile) |
| D5 | **Local LLM: Ollama + Bielik 11B** | Free, private, best Polish in 12 GB | Gemini free tier (low limits, personal-data restrictions) as fallback only |
| D6 | **OpenAI-compatible client** | One code path for any provider | LiteLLM (extra dependency with past supply-chain incidents) |
| D7 | **Domain Model + Data Mapper** (SQLAlchemy imperative) | Real rules, pure testable domain, best for the course | Active Record / Transaction Script everywhere |
| D8 | **PostgreSQL** | JSONB, reliable locking | SQLite (weaker concurrency between api and worker) |
| D9 | **DB-driven schedule + Docker restart** | PC not 24/7; catch-up for free | Always-on Raspberry Pi, systemd timers, cloud VM |
| D10 | **Separate api and worker processes** | The API stays responsive while the worker waits on the LLM | One process doing both |
| D11 | **Optimistic lock for edits, lease for runs** | Matches how likely and how costly each conflict is | Locking everything pessimistically |
| D12 | **Tailscale** | Private access, no open ports | Port forwarding (insecure), Cloudflare Tunnel (needs a domain) |
| D13 | **ntfy** for push | No Firebase, action buttons, free | FCM (setup), email |
| D14 | **`fake` marketplace** as a Service Stub | Safe development, deterministic tests, reliable demo | Testing against live OLX |
| D15 | **Sync code, no broker** | Simpler to learn and debug | asyncio, Celery + Redis |

---

## 15. Folder tour

```
DealHound/
├── docs/
│   ├── PLAN.md            ← full specification (reference)
│   ├── GUIDE.md           ← this guide (understanding)
│   ├── report.md          ← course report (written as we go)
│   ├── patterns.md        ← pattern → code links
│   └── uml/               ← PlantUML diagrams
├── .plan/research/        ← cited feasibility research
├── docker-compose.yml     ← the whole stack
├── .env.example           ← every setting with defaults (PLAN §19)
└── backend/
    ├── pyproject.toml     ← dependencies (§13)
    ├── alembic/           ← migrations
    ├── src/dealhound/
    │   ├── config.py          Settings loaded from .env (pydantic-settings)
    │   ├── bootstrap.py       composition root: builds real implementations
    │   ├── domain/            ★ business rules, no libraries
    │   │   ├── model/         entity.py, hunt.py, offer.py, conversation.py, events.py, account.py
    │   │   ├── values.py      PriceRange, Location, ExternalOfferRef, HuntCriteria, Assessment…
    │   │   ├── money.py       Money
    │   │   ├── pricing.py     OfferPrice special cases
    │   │   └── ports.py       MarketplaceSearch, MessageChannel (interfaces)
    │   ├── application/       ★ use cases
    │   │   ├── ports.py       AbstractUnitOfWork, LlmGateway, Notifier, Clock
    │   │   ├── services/      hunts.py, runner.py, conversations.py, ranking.py, decisions.py, queries.py
    │   │   └── guardrails.py
    │   ├── infrastructure/    ★ the outside world
    │   │   ├── persistence/   tables.py, mappers.py, repositories.py, queries.py, uow.py
    │   │   ├── marketplaces/  registry.py, olx/, fake/
    │   │   ├── llm/           gateway.py, schemas.py, prompts/*.md, fake.py
    │   │   └── notify/        ntfy.py, templates/
    │   ├── api/               main.py, auth.py, dto.py, assemblers.py, routers/
    │   ├── worker/            main.py (tick), housekeeping.py (Transaction Scripts)
    │   └── admin_cli.py       dealhound-admin
    ├── src/dealhound_cli/     user CLI: HTTP client only
    └── tests/                 unit/ integration/ pipeline/
```

**Where to start reading the code (once it exists):**
1. `domain/model/offer.py`
2. `application/services/runner.py`
3. `infrastructure/persistence/uow.py`
4. `api/routers/offers.py`

---

## 16. Pattern cheat sheet

One line each: what it means, then where it lives in DealHound. The full table is in PLAN §13.

| Pattern | In one sentence | DealHound |
|---|---|---|
| Domain Model | Objects that hold both data and business rules | `Offer.accept()`, state machine |
| Service Layer | A set of use-case methods that defines what the app can do | `DecisionService.decide()` |
| Transaction Script | One procedure per task, no objects | `housekeeping.purge_old_offers()` |
| Repository | A collection-like interface for loading and saving aggregates | `uow.offers.get(id)` |
| Data Mapper | A separate layer moves data between objects and tables | `mappers.py` (imperative mapping) |
| Metadata Mapping | The mapping is described as data, not code | `tables.py` |
| Unit of Work | Track changes, write them in one transaction | `with uow: …; uow.commit()` |
| Identity Map | One object per row per transaction | SQLAlchemy Session |
| Lazy Load | Load related data only when touched | `offer.conversation.messages` |
| Query Object | A query as an object, translated to SQL | `OfferQuery` |
| Identity Field | Store the DB id in the object | `Entity.id` (uuid) |
| Foreign Key Mapping | Object references become FK columns | `offers.hunt_id` |
| Dependent Mapping | A child saved by its parent's mapper | Conversation and Message via Offer |
| Embedded Value | A value object stored as columns of its owner | `price_amount`, `price_currency` |
| Serialized LOB | An object graph stored as one blob (JSON) | `criteria`, `assessment` JSONB |
| Single Table Inheritance | A class hierarchy in one table with a type column | `hunt_events` |
| Value Object | A small immutable object compared by value | `Location`, `PriceRange` |
| Money | A value object for amount + currency | `Money` |
| Special Case | A subclass for special situations instead of `None` checks | `FreePrice`, `UnknownPrice`, `NoConversation` |
| Layer Supertype | A common base class for a layer | `Entity`, `SqlAlchemyRepository[T]` |
| Separated Interface | Interface in one package, implementation in another | `ports.py` vs `infrastructure/` |
| Gateway | An object wrapping access to an external system | `OlxSearchGateway`, `LlmGateway` |
| Mapper | Translates between two independent objects | `OlxOfferMapper`, DTO assemblers |
| Plugin | Implementation chosen by configuration | `DEALHOUND_MARKETPLACES=olx` |
| Registry | A well-known place to find shared objects | `MarketplaceRegistry` |
| Service Stub | A fake implementation for testing | `fake` marketplace, `FakeLlmGateway` |
| Remote Facade | Coarse-grained interface for remote calls | `GET /dashboard`, `GET /offers/{id}` |
| Data Transfer Object | A plain object carrying data over the wire | `api/dto.py` |
| Front Controller | One handler receives all requests and dispatches | FastAPI app + middleware |
| Template View | Output text from templates with placeholders | Jinja2 notification templates |
| Optimistic Offline Lock | Detect conflicts with a version number | `version` columns → 409 |
| Pessimistic Offline Lock | Prevent conflicts by locking first | Hunt run lease |
| Coarse-Grained Lock | One lock for a group of objects | Offer version covers its conversation |
| Client Session State | Session data kept on the client | CLI `config.toml` |
| Database Session State | Session data kept in the DB | DRAFT hunt during creation |

---

## 17. Learning path

Read these alongside the milestones (PLAN §15), just before you need each one:

| When | Read | Why |
|---|---|---|
| Before M1 (domain) | *Architecture Patterns with Python* ("Cosmic Python"), ch. 1 Domain Modeling, free at https://www.cosmicpython.com/book/chapter_01_domain_model.html | Our domain layer follows this style exactly |
| Before M2 (persistence) | Cosmic Python ch. 2 Repository and ch. 6 Unit of Work; the SQLAlchemy 2.0 tutorial at https://docs.sqlalchemy.org/en/20/tutorial/ and imperative mapping at https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html | Data Mapper, UoW, Identity Map in Python |
| Before M3 (pipeline) | Cosmic Python ch. 4 Service Layer; Ollama structured outputs at https://docs.ollama.com/capabilities/structured-outputs | Use cases and LLM JSON |
| Before M4 (API + CLI) | FastAPI tutorial at https://fastapi.tiangolo.com/tutorial/; Typer at https://typer.tiangolo.com/ | Routers, DTOs, dependencies, CLI |
| Any time | Fowler's pattern catalog at https://martinfowler.com/eaaCatalog/ | Official one-page summaries of every pattern on your list |
| Before M8 (deploy) | Docker Compose at https://docs.docker.com/compose/; Tailscale at https://tailscale.com/kb/ | Running the stack on the PC |

---

## 18. Self-check quiz

Try to answer before opening the answers.

<details><summary>1. Why can the PC be turned off without losing scheduled hunts?</summary>
The schedule is data (<code>hunts.next_run_at</code>) in PostgreSQL, not timers in memory. On boot, Docker restarts the worker, and its first tick selects every overdue hunt and runs each once.
</details>

<details><summary>2. Why doesn't <code>domain/</code> import SQLAlchemy?</summary>
Data Mapper keeps the domain persistence-ignorant. Mapping is done from outside (<code>mappers.py</code>), so domain rules are plain Python, fast to test, and safe from library changes.
</details>

<details><summary>3. The worker and my CLI change offer 42 at the same moment. What happens?</summary>
Both read version 7. The first commit writes version 8. The second's <code>UPDATE … WHERE version=7</code> matches 0 rows, so StaleDataError, so HTTP 409. The CLI reloads and I retry. That's the Optimistic Offline Lock.
</details>

<details><summary>4. Why is there no <code>MessageRepository</code>?</summary>
Messages belong to the Offer aggregate (Dependent Mapping). They're always loaded and saved through the Offer, and the Offer's version locks them too (Coarse-Grained Lock).
</details>

<details><summary>5. How would you add a second marketplace?</summary>
Create <code>infrastructure/marketplaces/&lt;site&gt;/</code> implementing <code>MarketplaceSearch</code> and <code>MessageChannel</code> (Gateways + Mapper), register its factory in <code>bootstrap.py</code>, and add its name to <code>DEALHOUND_MARKETPLACES</code>. Domain, application and API don't change.
</details>

<details><summary>6. Why is the LLM called outside the database transaction?</summary>
An LLM call takes about 8 s. Holding a transaction open that long blocks other writers and makes conflicts more likely. So: call the LLM first, then open a short Unit of Work to save the result.
</details>

<details><summary>7. What stops a seller's message from hijacking the bot?</summary>
Listing and reply text are treated as untrusted data in delimited blocks. Outputs are schema-constrained. The only thing ever sent is a length-capped <code>SellerMessage</code> that passes through the guardrails, and money decisions need my confirmation.
</details>

<details><summary>8. Why are the API and worker separate processes but one Docker image?</summary>
Separate processes, so the API stays responsive while the worker waits on the LLM or OLX. One image, because it's one codebase with two entry points, so there's no duplication.
</details>

<details><summary>9. What's the difference between the Service Layer and the Domain Model?</summary>
The Domain Model holds the <em>rules</em> (can this offer be accepted?). The Service Layer <em>orchestrates</em> a use case: open a UoW, load objects, call domain methods, call gateways, commit.
</details>

<details><summary>10. Why is the CLI forbidden from importing backend internals?</summary>
So it uses only the REST API, exactly like the future Android app. If the CLI can do everything over HTTP, the app is guaranteed to be possible without backend changes.
</details>
