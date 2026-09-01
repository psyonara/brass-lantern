# Brass Lantern — Development Roadmap

A Python library for authoring interactive fiction. Writers build games primarily
by declaring class instances with attributes and methods, in the spirit of Inform 6's
object tree and action pipeline, with select borrowings from TADS. No DSL, no
compiler: a game is a Python program that imports `brasslantern`.

The bundled example and documentation game is **The Night Shift Reboot**
(see `example-game.md`), a three-room puzzle chosen because it exercises every
fundamental world-model mechanic: maps, containment, locks, light, NPC state,
action interception, and a win condition.

This roadmap is ordered so the example game can be developed one feature at a
time: §3 defines the game, §4 gives the build order (one playable feature per
milestone), and §5–§9 are the architecture reference that each build step
draws on.

---

## 1. Design goals

1. **Declarative authoring.** The 90% case is writing `Room` and `Thing`
   subclasses/instances with fields (`name`, `description`, `lit`, `locked`) and a
   few overridden hooks (`before`, `after`, `each_turn`). Programmers write as
   little imperative glue as possible.
2. **Pythonic surface.** Plain classes, useful `__repr__`, sensible defaults,
   keyword arguments, type hints throughout. Behaviors are opt-in via mixin
   "traits" (`Openable`, `Lockable`, `Readable`, `Switchable`, ...) rather than
   boolean attribute soup, while simple boolean fields still work.
3. **Inform 6 heritage.** A single containment tree containing rooms, things,
   actors, and doors; a scope model; before/after interception running
   outermost-in; react-before for out-of-scope bystanders; daemons and
   `each_turn`; darkness handling; doors as first-class objects.
4. **TADS borrowings.** A *verify* stage before actions commit (cheap,
   side-effect-free checks that make implicit actions and NPC-initiated actions
   safe); travel modeled as connector objects rather than raw pointers; a
   deferred sense/visibility model as a future direction.
5. **Headless by default.** Input/output behind a `GameIO` protocol. The library
   never calls `print` or `input` directly, which makes games embeddable (CLI,
   notebook, web) and, critically, makes transcript testing trivial.
6. **Batteries included.** A standard library of verbs (take, drop, examine,
   open, unlock, go, give, ...) that authors extend or override per-object.

## 2. Non-goals (for 1.0)

Explicit exclusions to keep scope honest. A non-goal is not "never" — several
of these live in the post-1.0 parking lot (§4).

- **No custom syntax or preprocessor.** Games are ordinary Python modules:
  importable, debuggable, and testable with stock tooling. Authors pay no
  second-language tax.
- **No VM, no compiler, no compatibility mode.** We ship a library, not a
  compiler target, and we do not attempt to run or translate Inform or TADS
  sources.
- **Single player, single narrator.** One player actor, one loop. Multiplayer
  and concurrent sessions are rejected early because they warp the runtime's
  design if allowed in.
- **No IDE, map GUI, or release tooling.** Bundling, cover art, and release
  packaging are outside the library's job (parking lot at best).
- **No ML anywhere in the loop.** No LLM narration, no probabilistic parsing
  (§8.1) — output must be bit-for-bit reproducible for testing.
- **No API stability promise before 1.0.** Semver starts at 1.0.0; the 0.x
  series may break the authoring surface between milestones, with changes
  noted in the changelog.

---

## 3. The example game: *The Night Shift Reboot*

The full spec lives in `example-game.md`. It doubles as the integration test
and the tutorial backbone: the documentation walks through building it, one
feature at a time, in exactly the order the milestones below deliver it.

The player is a junior sysadmin on the night shift. The master server is down;
the goal is to reach the server room and press the physical reboot button.
Three rooms (break room → dark hallway → locked server room), one NPC, and a
handful of objects gate the way.

The canonical solution maps to features, and each feature is one milestone:

| Solution step | Mechanic exercised | Delivered in |
|---|---|---|
| 1. Make coffee | Custom verb, runtime object creation | M3 |
| 2. Give coffee to dev | `Actor`, `give`, NPC state machine, scripted drops | M4 |
| 3. Unlock toolbox with key | `Lockable`, two-noun actions, implicit take | M5 |
| 4. Take flashlight | `Take`, container contents revealed | M5 |
| 5. Turn on flashlight | `Switchable`, `LightSource` | M6 |
| 6. Go north (dark hallway) | Darkness veto, light-in-scope check | M6 |
| 7. Unlock door with keycard | Door as lockable travel connector | M7 |
| 8. Go north | Travel through a door | M7 |
| 9. Push reboot button | Custom action, endgame | M8 |

M1 delivers the room itself and M2 the enabling layer (`take`, inventory, and
the keycard veto that makes the puzzle observable).

Acceptance test: a scripted transcript of the nine-step walkthrough (plus
deliberate wrong moves: taking the keycard early, entering the dark hallway)
runs green in CI from M8 onward.

---

## 4. Build order

Sizes are rough (S = days, M = 1–2 weeks, L = longer), assuming one developer.

Each milestone delivers **one playable feature** of the example game, in the
order the solution path needs it. A runnable game exists from M1 onward; library
machinery is introduced only when the feature at hand demands it. The
architecture sections (§5–§9) are the reference for what each step introduces;
the "done when" lines are the acceptance criteria.

### M0 — Scaffolding (S)
No game feature; repo plumbing.
- `pyproject.toml`, src layout, Python 3.12+, `ruff`, `mypy` (strict), `pytest`,
  CI running lint + types + tests.
- Package skeleton with empty modules per §5.1; README stub.
- **Done when:** `pip install -e .` works and CI is green on an import test.

### M1 — Feature: the Break Room (M)
The game boots: you can stand in the break room, look around, examine things.
- World model core (§6.1): `Thing`, `Room`, containment tree, `Player`,
  names/adjectives, `lit`.
- `GameIO` plus a minimal `Game` loop with a stub parser hard-wiring `look`,
  `examine`, `quit`; room and object description rendering.
- Break Room contents as inert things: couch, coffee machine, table, toolbox,
  the slumbering senior dev, keycard (concealed in his hand).
- **Done when:** `look` describes the room; `examine <thing>` prints its
  description; `quit` exits; containment-tree unit tests pass.

### M2 — Feature: hands (M)
You can take, carry, and drop things — and the dev won't let you take the
keycard.
- Parser v1 (§8): lexer, dictionary from names/adjectives, single-noun grammar
  lines, basic disambiguation.
- Action pipeline (§7): verify stage, before/after interception order, default
  messages; `take`, `drop`, `inventory`, `wait`; turn counter and meta-action
  clock exemption.
- First interception: the keycard's `before` hook vetoes taking it while the
  dev sleeps (the puzzle becomes observable before it is solvable).
- **Done when:** take/drop/inventory round-trips in the Break Room;
  `take keycard` is refused with a mumble; interception-order tests pass.

### M3 — Feature: coffee (M)
You can make coffee.
- Custom verbs (§7): grammar registration; `make`/`brew coffee` handled by the
  machine's before-hook; runtime object creation (the cup); initial vs.
  post-change descriptions.
- **Done when:** `make coffee` produces a takeable cup of coffee; repeating
  the command gets a sensible refusal.

### M4 — Feature: waking the Senior Dev (M)
Giving the dev coffee changes the world.
- `Actor`/`Player` split, NPC inventory; `give`/`show` with two-noun grammar
  (`give X to Y`, `give Y X`).
- NPC state machine (`asleep` → `awake`): scripted drops put the keycard and
  small key on the table; descriptions change; the keycard veto retires with
  his `react_before` no longer firing.
- Disambiguation under real load: small key vs. keycard.
- **Done when:** from a fresh game, coffee given → dev awake → keycard and
  small key present and takeable.

### M5 — Feature: the toolbox (M)
You can unlock, open, and loot the toolbox.
- Traits (§6.2): `Container`, `Openable`, `Lockable`; open/close/lock/unlock
  verbs; two-noun `unlock [noun] with [held]`; implicit take of the key;
  closed containers hide contents from scope (§6.5).
- **Done when:** solution steps 3–4 — unlock toolbox with the small key, open
  it, take the flashlight; container and scope tests pass.

### M6 — Feature: light and darkness (L)
The hallway exists, and it is dark.
- Multi-room maps and the `go` action (§6.3); `Switchable` and `LightSource`
  traits; `turn on`/`turn off`.
- Darkness model (§6.4): scope restriction in darkness, author-controlled
  travel veto (the loose cables).
- **Done when:** solution steps 5–6 — the flashlight turns on and lights;
  `north` enters the hallway only with a lit light source; darkness and
  scope-restriction tests pass.

### M7 — Feature: the server room door (M)
The last barrier.
- `Door` as travel connector and lockable thing (§6.3): visible and operable
  from both sides; `unlock door with keycard`; travel through a door;
  door-state interception of `go`.
- **Done when:** solution steps 7–8 — the door unlocks with the keycard and
  `north` enters the server room, reboot button in sight.

### M8 — Feature: victory — a complete game (S)
You can win.
- Custom action `push`/`press button`; endgame (§9.3): `end_story(VICTORY)`,
  epilogue, final-question menu; `restart`.
- The nine-step walkthrough becomes the canonical transcript test, plus
  adversarial scripts (take the keycard early; enter the dark hallway; every
  wrong door state).
- **Done when:** the full solution runs green from a fresh game; the game
  lives in `examples/night_shift/` and is runnable.

### M9 — Hardening: robustness and meta (M)
Not a game feature — a hardening pass once the game is complete.
- Pronouns, `again`, `all`/`all except`, multiple-object lists; scoring;
  `save`/`load`, `undo`; transcript logging; parser niceties (oops, spelling)
  as time allows (§8.3, §9.4).
- **Done when:** save/load round-trips mid-game; `undo` restores exact state;
  the walkthrough transcript is still green.

### M10 — Documentation and 1.0 (M)
- Tutorial: *Building The Night Shift Reboot*, one chapter per milestone, in
  this same build order; API reference; authoring guide (traits, hooks,
  custom verbs, messages).
- Example game packaged and runnable via `python -m night_shift`;
  default-message audit; docstrings; PyPI release; tag v1.0.0.
- **Done when:** a reader with no IF background completes the tutorial
  without touching library internals.

### Post-1.0 ideas (parking lot)
- NPC agendas, pathfinding, and autonomous behavior (TADS-style).
- Full sense model (sound/smell/sight granularity) and touch scope.
- ASK/TELL conversation system.
- Web frontend over `GameIO`; `prompt_toolkit` terminal with completion.
- Author tooling: map verification, transcript diffing, bundle/packaging.
- i18n for library messages; gender-neutral pronoun handling.

---

## 5. System overview

Five subsystems, layered:

```
        ┌─────────────┐
        │   GameIO    │  terminal / test / web frontends
        └──────┬──────┘
               │
        ┌──────┴──────┐
        │   Parser    │  tokenize → dictionary lookup → grammar match
        │             │  → noun resolution → pronoun handling
        └──────┬──────┘
               │  Action(noun, second, ...)
        ┌──────┴──────┐
        │   Action    │  verify → before hooks → execute
        │  pipeline   │  → after hooks → announce
        └──────┬──────┘
               │
        ┌──────┴──────┐
        │ World model │  Things, Rooms, Actors, Doors,
        │             │  containment tree, scope, light
        └──────┬──────┘
               │
        ┌──────┴──────┐
        │   Runtime   │  turn sequence, daemons, clock,
        │             │  game state, save/load/undo, endgame
        └─────────────┘
```

A game author touches the world model and hooks almost exclusively; the parser,
pipeline, and runtime are library machinery that authors configure indirectly.

### 5.1 Module layout

```
src/brasslantern/
    __init__.py            # re-exports the authoring vocabulary
    world/
        thing.py           # Thing, traits/mixins, containment, contents
        room.py            # Room, map connections, darkness
        actor.py           # Actor, Player, inventory
        door.py            # Door as travel connector with openable/lockable
        scope.py           # scope calculation, add_to_scope, reachability
        directions.py      # Direction value type and the standard compass
    parser/
        lexer.py           # tokenization, word splitting
        dictionary.py      # word → object(s) index built from name/adjectives
        grammar.py         # grammar lines, token types (noun, held, creature...)
        resolve.py         # disambiguation ("which do you mean..."), pronouns
    actions/
        base.py            # Action classes, verify/check/execute, implicit take
        movement.py        # go, enter, exit
        manipulation.py    # take, drop, inventory, put in/on, throw at
        openable.py        # open, close, lock, unlock, switch on/off
        social.py          # give, show, ask/tell (stub)
        meta.py            # look, again, score, save, load, undo, restart, quit
    runtime/
        game.py            # Game object, main loop, turn sequence
        events.py          # each_turn, daemons, scheduled events
        endgame.py         # victory/death, end-story text, epilogue
        state.py           # snapshots, save/load, undo stack
    io/
        base.py            # GameIO protocol, text buffering, styles
        terminal.py        # stdin/stdout backend
    util/
        text.py            # message templates, pronoun-aware printing
```

### 5.2 Layering rules

Dependencies point downward only. These rules keep a game a plain call graph
rather than a framework tangle:

- The **world model** knows nothing about actions, the parser, or I/O; it can
  be inspected and mutated headlessly — the basis of NPC logic and tests.
- **Actions** depend on the world model, never on the parser. Every action is
  directly callable in code (`Take(flashlight).perform(player)`) — how
  implicit actions, NPC commands, and walkthrough tests drive the game
  without a parser in the room.
- The **parser** produces actions but never executes them; disambiguation
  questions round-trip through `GameIO`, not through the world model.
- The **runtime** is the only layer that advances time, ends the story, or
  touches persistence.
- Only frontends import `io`; nothing below `actions` does.

---

## 6. Core world model

### 6.1 The containment tree

One tree holds everything, Inform-style. Rooms are the roots; every object has a
`parent`. `Player` is just an `Actor` with special handling by the runtime.

```python
from brasslantern import Room, Actor, Container, Openable, Lockable, Thing

class BreakRoom(Room):
    name = "Break Room"
    lit = True
    description = "Fluorescent lights hum over a worn couch, a coffee"
                  " machine, and a cluttered table."

class SeniorDev(Actor):
    name = "senior developer"
    state = "asleep"
    description = "He is slumped on the couch, snoring, a keycard"
                  " dangling from his hand."

class Toolbox(Thing, Container, Openable, Lockable):
    name = "toolbox"
    description = "A dented red toolbox with a small brass padlock."
    lockable_with = "small key"   # or a reference to the key object
    # locked, open, etc. default sensibly; constructor kwargs also work
```

Simple scenery can be plain instances:

```python
table = Thing("table", "A cheap folding table.", parent=break_room)
```

### 6.2 Fields vs. traits vs. hooks

- **Fields** answer "what is true": `name`, `adjectives`, `description`, `lit`,
  `initial_description`, `scenery`, `concealed`, `portable`.
- **Traits** (mixin classes) answer "what can it do": `Container`, `Supporter`,
  `Openable`, `Lockable`, `Switchable`, `Readable`, `LightSource`, `Door`.
  Traits contribute verbs, default messages, and state booleans.
- **Hooks** answer "what does it do differently": `before(action)`,
  `after(action)`, `before_take`, `after_drop`, ... plus `react_before` /
  `react_after` for bystanders (used for the Senior Dev's keycard refusal),
  `each_turn`, `add_to_scope`.

### 6.3 The map

Rooms hold direction → connector mappings. A connector is either a plain room
reference, a `Door`, or (future) a scripted connector:

```python
break_room.north = Hallway        # plain connection
Hallway.south   = break_room

class ServerRoomDoor(Door):
    name = "server room door"
    Hallway.north = ServerRoomDoor(to=ServerRoom, direction="north")
    # door is also a lockable thing sitting between the rooms
```

Doors occupy the connection *and* the object tree (parent = one of the rooms,
visible/operable from both sides), exactly as in Inform.

### 6.4 Light and darkness

Rooms and things have `lit`. The runtime computes darkness from the actor's
location and light sources in scope. In darkness: describe the room as "The
hallway is pitch black...", restrict scope to carried light sources and the
actor's own body, and veto travel the author can override — which is precisely
the Hallway puzzle (cables you'd trip over) in the example game.

### 6.5 Scope

Default scope: the actor's location, its contents (recursively, respecting
open/closed containers), the actor's inventory, plus `add_to_scope` extras.
Sight vs. touch (a keycard *visible* on the sleeping dev's person, a switch
*reachable* only if the flashlight is held) is resolved through scope +
reachability rules; a TADS-style full sense model (sound, smell, distant touch)
is deferred.

---

## 7. Action pipeline

Every parsed command becomes an `Action` instance (`Take(toolbox)`,
`Give(coffee, senior_dev)`), processed in stages:

1. **Verify (TADS borrowing).** Cheap checks with no side effects: is the noun
   in scope? Is the toolbox openable? Would this action be absurd? Failures
   here can trigger *implicit actions* ("(first unlocking the toolbox)") and
   are safe to probe from NPC logic.
2. **Interception.** Global `Game.before` → location `react_before` →
   bystanders in scope → target objects' `before`/`before_<verb>`. The first
   hook returning `HANDLED` stops the pipeline (Senior Dev pulls the keycard
   away here).
3. **Execute.** The action's own method changes world state.
4. **Announce & after-hooks.** Default message (overridable), then `after`
   hooks, room `react_after`, global `Game.after`.
5. **End of turn.** `each_turn` of location and contents, then daemons, then
   the clock/turn counter. Meta actions (look, score, inventory) do not
   advance the clock.

Actions are declared with grammar, so custom verbs are one class:

```python
class MakeCoffee(Action):
    verbs = ["make", "brew"]
    grammar = [ ("coffee",) , ("[noun] coffee",) ]
```

---

## 8. Parser

### 8.1 Strategy: grammar-table parsing, not NLP

No NLP tooling (`nltk`, `spaCy`, LLM-based parsing). IF commands are not
natural-language prose; they are a tiny imperative language with a closed,
game-specific vocabulary. The parser must be:

- **Deterministic** — identical input always parses identically; transcript
  testing and fairness to the player both depend on it.
- **Vocabulary-aware** — the dictionary is generated from the author's objects
  (`toolbox`, `small`, `keycard`); unknown words yield precise errors
  ("I don't understand the word 'spanner'").
- **Scope-aware** — meaning comes from the world model: `take key` resolves
  against what is currently in scope, not against a language model.
- **Zero-dependency** — the parser runs on the stdlib alone.

This is the Infocom/Inform 6/TADS lineage ported to Python: Inform's grammar
tables become verb class attributes; TADS 3's `GrammarProd` becomes grammar
lines. The only "fuzzy" layer is optional and post-1.0 (edit-distance spelling
tolerance, "oops" correction) — forgiving, but still deterministic. ML-based
parsing is a non-goal.

### 8.2 The pipeline

1. **Lexical stage.** Tokenize and normalize input; look words up in the game
   dictionary built automatically from every object's `name`/`adjectives`
   (authors may add extra words); abbreviation matching when unambiguous
   (`tab` → table); split multi-commands on periods.
2. **Grammar match.** Each verb declares ordered grammar lines with typed
   tokens — `noun`, `held`, `creature`, `number`, `topic`, `direction` — e.g.
   `unlock [noun] with [held]`. Lines are scored Inform-style: the best full
   match wins; partial matches produce targeted errors ("I only understood
   you as far as wanting to unlock something").
3. **Resolution.** Dictionary hits are intersected with scope; multiple
   candidates trigger the "Which do you mean, the small key or the keycard?"
   loop (with re-asking), zero candidates produce "You can't see any such
   thing." Pronouns `it`/`him`/`her`/`them` track the last resolved noun,
   per gender/number.

### 8.3 Command niceties

- `again` (repeat last command), `all`/`all except`, comma-separated object
  lists, quoted topics for future ASK/TELL.
- Deferred: smart defaulting (e.g., "drink" → obvious drinkable in scope).

---

## 9. Runtime

`Game` wires the pieces and owns the loop. It is deliberately boring: all
interesting behavior lives in world-model hooks, which the runtime calls in a
fixed order.

### 9.1 Turn sequence

```
read → parse → act → end-of-turn events → check endgame → status update → repeat
```

1. **Read.** Fetch a line via `GameIO` — or the next item from an injected
   command list; tests never touch a terminal.
2. **Parse.** Grammar match and noun resolution; disambiguation questions
   may consume further input within the same turn.
3. **Act.** The action pipeline (§7) runs to completion.
4. **End-of-turn events, in a fixed order.** The actor's `each_turn`, then
   the location's, then the location contents' in declaration order; then
   active daemons in registration order; then any scheduled events whose
   time has come.
5. **Check endgame.** If an ending was declared, print the epilogue and stop
   the loop.
6. **Status update.** Turn counter, score, and — if enabled — the in-world
   clock. A rendered status line is a frontend concern (§11.5).

Turn accounting follows classic semantics: unparseable input and
disambiguation questions cost no turn; everything else does, even failed
actions, unless an author's hook says otherwise. Meta actions (`look`,
`score`, `inventory`, `again`, `save`) skip end-of-turn processing entirely.

### 9.2 Time and events

- **`each_turn`** — runs every turn on the actor, the location, and its
  contents; the workhorse for atmosphere and puzzle reactivity.
- **Daemons** — per-object routines started and stopped at runtime
  (`obj.start_daemon()`), persisting until stopped or their owner leaves
  the tree.
- **Scheduled events** — fire at a chosen future turn ("in three turns, the
  janitor arrives"): Inform's time mechanism.
- **In-world clock** — optional turn-based or action-based time for timed
  puzzles; off by default (the example game is untimed).

### 9.3 Score and endgame

- `Game.award(points, reason)`, with Inform-style rank titles and optional
  score-rise notifications (off by default).
- `Game.end_story(VICTORY | DEATH | custom, text)` — prints the epilogue,
  offers the RESTART / RESTORE / UNDO / QUIT menu, stops the loop. The
  reboot button ends the game this way.
- Epilogue text and the final-question menu are override hooks; even small
  games customize them.

### 9.4 Save, load, undo

- **Undo** snapshots after every completed turn: the object tree plus runtime
  state (turn count, daemons, pronouns, random seed). `undo` restores the
  last snapshot; correctness is property-tested (mutate → undo →
  deep-compare).
- **Save/load** serializes the same snapshot into a versioned envelope
  (format choice: §11.3). Saves record game and library versions; loading
  across library upgrades is best-effort and documented as such.
- **Restart** re-instantiates the world from the game's `start()` entry
  point — which is also how transcript tests get a fresh world cheaply.

---

## 10. Testing strategy

### 10.1 Layers

- **Unit** per subsystem: tokenization and grammar-matching tables, dictionary
  building from names/adjectives, scope computation (darkness, closed
  containers, `add_to_scope`), interception order, connector and door logic.
- **Integration (transcript).** Headless `GameIO` makes a game a pure function
  of its command list: feed commands, diff output — Inform's `intest` idea,
  trivial here by construction. The example-game walkthrough is the canonical
  transcript, alongside adversarial scripts (take the keycard early; enter
  the dark hallway; every wrong door state).
- **Property-based (hypothesis, optional).** Parser invariants — any word
  sequence yields an action, an error, or a question, and never mutates the
  world; undo round-trips (mutate → undo → deep-compare).

```python
def test_walkthrough():
    game = NightShift(io=ScriptedIO(WALKTHROUGH_COMMANDS))
    game.run()
    assert_transcript(game.io.transcript, "walkthrough.expected")
```

### 10.2 Determinism

- Canonical ordering everywhere: contents lists, scope, and message output
  follow declaration order in the object tree, so transcripts are stable.
- Any randomness (message variants) draws from a runtime-owned seeded RNG;
  tests pin the seed.
- Transcript fixtures are versioned and regenerated deliberately; their diffs
  are reviewed in PRs — in effect, the transcripts are the behavioral spec.

### 10.3 Toolchain

- `pytest`, `ruff`, `mypy --strict` on every push; CI across the supported
  Python versions (3.12+).
- Coverage gates on the parser and world model only — the subsystems where
  silent bugs hide — rather than a global quota.
- Transcript fixtures double as documentation examples, so the docs' prose is
  tested and cannot silently rot.
- The authoring API's type signatures are part of the public contract:
  strict checking, no `Any` leaks at the boundary.

## 11. Open questions

1. Authoring ergonomics: class-based only, or also a functional/`Thing(...)`
   constructor style with per-instance hook lambdas? Support both; measure
   friction in the tutorial before 1.0.
2. How should custom two-noun verbs be declared most ergonomically (decorator
   vs. grammar class)?
3. Save format: pickle (fast, fragile) vs. custom JSON (stable, slower)?
   Start pickle-adjacent internally, wrap in a versioned envelope.
4. Should `go` be vetoed in darkness by default (Inform allows blundering
   into the dark) or by author policy? The example wants author-controlled
   veto; make it a library default with an override flag.
5. Terminal niceties (color, status line) vs. staying dumb-terminal portable?
   Keep `GameIO` style hints abstract; decide in M9.
