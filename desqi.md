  
Design Doc: Mobile Game Notation App (Xiangqi-First)

**Author:** Xiangyang Miao  
**Status:** Draft  
**Last updated:** 2026-04-20

# 1\. Overview / Summary

Players who want to record their over-the-board xiangqi games on a phone today must choose between general-purpose note apps (no rules, no replay) and online-play apps (heavy, account-required, not optimized for capture). There is no fast, offline, capture-first tool for xiangqi.  
This doc proposes a phone-first, offline-first notation app. The MVP delivers fast tap-to-record entry with legal-move validation, a local game library, and export/import in zhong shi ji pu and WXF. The architecture isolates xiangqi behind a *Variant* plugin so that Western chess, Go, and Shogi can be added later without changes to the library, replay, or storage layers. The long-term differentiator is Phase 3 OCR of handwritten scoresheets — useful precisely in the tournament setting where phones cannot be at the board.

# 2\. Goals & Non-Goals

## 2.1 Goals

**Primary goal:** Help xiangqi (Chinese chess) players capture their games on a phone for later review, study, and sharing.  
**Secondary goals:**

* Fast manual move entry suitable for real-time use during casual play (target: under 1 second per move)  
* Photo capture of handwritten scoresheets, converted to a digital game via OCR \+ legal-move validation \-- the long-term differentiator  
* Local-first game library: replay, annotate, export to standard formats (中式记谱 and WXF)  
* Architecture extensible to other turn-based board games (Western chess, Go, Shogi) without rewriting the core engine \-- xiangqi is the first instance, not a hardcoded special case  
* Offline-first; cloud sync is optional, not required

## 2.2 Non-Goals

* **Online play / real-time multiplayer.** Existing apps (天天象棋, etc.) own this space. We are a notation and review tool, not a play platform.  
* **Engine analysis at MVP.** Possibly Phase 2+. Adds binary size, battery cost, and complexity.  
* **Use during rated tournaments.** FIDE, CXA, and most national federations prohibit phones at the board. Not solvable at the product layer.  
* **Tournament-certified scoresheet device.** A regulated product category requiring federation certification \-- different business and scope.  
* **Web or desktop client at launch.** Phone-first. Other form factors are deferred.  
* **Coaching / lesson content.** This is a capture tool, not a learning platform.  
* **Social network features** (followers, feeds, comments). Shareable game files are sufficient.  
* **Building our own ML/OCR stack from scratch.** Use off-the-shelf OCR libraries; the value is in the legal-move post-processing layer, not the recognizer itself.

# 3\. Background & Motivation

Why does a mobile xiangqi notation app matter? Who are the target users (OTB players, club players, coaches, students)? Why does a mobile xiangqi notation app matter? Who are the target users (OTB players, club players, coaches, students)? What's missing from existing solutions?

# 4.0 Glossary / Ubiquitous Language

These terms are used precisely throughout the doc. Where common usage is ambiguous (notably "move"), the table picks one meaning and sticks to it.

| Term | Definition |
| :---- | :---- |
| Variant | A game family the app supports (xiangqi, Western chess, Go, Shogi). Selects rules, renderer, and notation parser. |
| Game | One complete or in-progress instance of a Variant, owned by the user's library. Aggregate root. |
| Ply | One side's single action. The atomic unit of game progress. |
| Move | Synonym for Ply in this doc. "Full move" (Red \+ Black) is not used as a noun; when needed, say "move pair" or "round". |
| Side | RED or BLACK. The two parties in a xiangqi game. |
| Square | A board coordinate (file, rank). A pure address; carries no piece information. |
| Position | Full board snapshot at a point in time (piece placement \+ side-to-move). |
| Source | The provenance of a Game: AUTHORED (user-entered), IMPORTED (received file), CXA (public archive). |
| Annotation | Free-form text or evaluation symbol attached to a Move or to a Game. |
| Result | The outcome of a Game (Red wins / Black wins / Draw / Abandoned) plus optional reason. |
| Scoresheet | A photo of a handwritten game record plus its OCR output (Phase 3). |
| Provenance | Source-specific attribution (e.g. CXA archive id, fetch time). Not user-editable. |

# 4\. User Stories / Use Cases

*Concrete scenarios that drive the design. Each story names the actor, the situation, and the outcome.*

## US-1: Live capture at the chess club (primary)

Two players meet at a club for a casual game. Neither has pen and paper. One of them opens the app on their phone, picks the game variant (xiangqi), and taps each move on the board as it is played. At the end, the full game is saved to their library, ready to share or review.  
Implications:

* Extremely fast move entry; minimal taps per move; resilient to interruption (phone locks, calls, low battery)  
* Legal-move validation prevents typos that desync the rest of the game

## US-2: Post-game review with a coach

A player goes home after a club game, opens their saved game, and shares it with their coach. They step through it together (in person or remotely), pause on key moves, and add annotations or comments about good and bad decisions. The annotated game stays in their library.  
Implications:

* Smooth move-by-move replay UI  
* Per-move annotations (text, marks, evaluation symbols)  
* Easy export/share in standard formats (中式记谱, WXF, image, link)

## US-3: Solo capture

Only one of the two players uses the app; that player records both sides during the game without disrupting their own play.  
Implications:

* Input fast enough that it does not steal time from the player's own moves  
* Clear turn indication so the recorder doesn't lose track of side-to-move

## US-4: Photo of paper scoresheet (Phase 3 differentiator)

A player has a paper scoresheet from a tournament \-- where phones were not allowed at the board. At home, they snap a photo of the scoresheet, the app recognizes the handwritten moves, validates them against the rules of the game, and produces a digital game in their library.  
Implications:

* Camera capture flow, OCR pipeline, post-processing with legal-move validation  
* An interactive correction UI for moves the OCR is uncertain about

## US-5 (stretch): Personal library search

Over time the player accumulates many games. They want to find a specific one by opponent, date, opening, result, or annotation text. Deferred past MVP \-- basic library list/open/delete is in scope, but advanced search is a stretch goal.  
Implications (when built):

* Structured metadata stored per game (players, date, result, event, opening tag)  
* Full-text and structured search

## US-6: Replay-only viewer

A player receives a shared game file (or link) from a friend or coach and wants to step through it on their phone without editing or owning the file.  
Implications:

* Import flow accepts standard formats (中式记谱, WXF, PGN for other variants)  
* A read-only mode that distinguishes received games from authored games

## US-7: Browse public game database (CXA)

A player wants to study famous games \-- past tournaments, top players, classic matches. From inside the app they browse and search the CXA public game archive (中国象棋协会), open a game, and step through it the same way they would step through their own.  
Implications:

* An external content source \-- the app is not just a personal-game tool  
* Read-path integration with CXA archives (TBD: requires research on CXA's API, terms of use, and data format)  
* Shared replay/annotation UI between personal games and public games  
* Graceful offline behavior \-- public games cached after first view

# 5\. Requirements

*Each requirement is tagged with the user story (or stories) it serves so the trace is preserved. IDs are stable references for downstream sections.*

## 5.1 Functional

**FR-1** (US-1, US-3, US-7): Display a xiangqi board with the standard starting position when a new xiangqi game is created.  
**FR-2** (US-1, US-3): Accept a move via tap-source then tap-destination on the board.  
**FR-3** (US-1, US-3, US-4): Validate every entered move against xiangqi rules; reject illegal moves with visible feedback.  
**FR-4** (US-1, US-3): Persist each accepted move to local storage immediately; no manual save action required.  
**FR-5** (US-1, US-2, US-3): User-set game result. App shall let the user end any in-progress game by selecting a result \-- Red wins, Black wins, Draw, or Abandoned/Incomplete \-- and optionally a reason (checkmate, resignation, time forfeit, agreed draw, other). The app does NOT auto-detect end conditions in MVP. Auto-detection may be revisited in a later phase.  
**FR-6** (US-1, US-3): Display the side-to-move at all times during recording.  
**FR-7** (US-2, US-6, US-7): Provide forward / backward navigation through any game (move-by-move and jump-to-position).  
**FR-8** (US-2): Allow per-move text annotations on any saved game.  
**FR-9** (US-2): Allow standard evaluation symbols (\!, ?, \!\!, ??, \!?, ?\!, \=) on any move.  
**FR-10** (US-2, US-6): Export a saved game as a file in 中式记谱 and WXF formats.  
**FR-11** (US-2, US-6): Share a saved game via the OS share sheet.  
**FR-12** (US-6): Import a game file via share sheet, file picker, or URL (formats: 中式记谱, WXF).  
**FR-13** (US-6): Distinguish imported / received games (read-only) from authored games in the library.  
**FR-14** (US-1, US-2, US-6, US-7): Provide a library view that lists all games with metadata (players, date, result, source).  
**FR-15** (US-1, US-2): Allow opening, renaming, and deleting any authored game from the library.  
**FR-16** (US-4, Phase 3): Accept a camera or gallery photo of a xiangqi scoresheet as input.  
**FR-17** (US-4, Phase 3): Produce a candidate move sequence from the scoresheet image and validate it against rules.  
**FR-18** (US-4, Phase 3): Surface uncertain or illegal recognized moves to the user for inline correction; on confirmation, save as a normal game.  
**FR-19** (US-7): Browse and search the CXA public game archive (search fields TBD pending API research).  
**FR-20** (US-7): Cache opened CXA games for offline replay; surface cache state to the user.  
**FR-21** (extensibility goal): The rules engine, board renderer, and notation parser shall be pluggable per game variant. Adding a new game (e.g. Western chess, Go) shall not require modifying core library, replay, or export code.  
**FR-S1** (US-5, stretch): Search saved games by opponent, date, opening, result, and annotation text.

## 5.2 Non-Functional

**NFR-1** Performance (US-1, US-3): Move entry shall complete in under 1 second from final tap to on-screen confirmation, on a reference device (Android, Snapdragon 7-series, 4 GB RAM, Android 13+).  
**NFR-2** Performance (US-2, US-6, US-7): Replay step (one move forward / back) shall complete in under 100 ms.  
**NFR-3** Performance (US-7): First load of a CXA game shall complete in under 5 seconds on a typical 4G connection.  
**NFR-4** Performance (US-4, Phase 3): OCR of a single complete scoresheet shall complete in under 30 seconds on the reference device.  
**NFR-5** Reliability (US-1, US-3): An in-progress game shall survive app backgrounding, OS interruption, force-close, and device reboot without data loss.  
**NFR-6** Reliability (cross-cutting): Saved games shall survive OS upgrade and app upgrade.  
**NFR-7** Offline (cross-cutting): All MVP features except US-7 shall function fully with no network connectivity.  
**NFR-8** Offline (US-7): If the CXA service is unavailable, the app shall fall back to cached content with a clear indicator of degraded mode.  
**NFR-9** Battery (US-1, US-3): Active recording shall consume no more than 5% battery per hour on the reference device (placeholder; refine after first profiling).  
**NFR-10** Privacy: No game or user data shall leave the device without an explicit user action (export, share, cloud sync).  
**NFR-11** Security: When cloud sync is added, game data shall be encrypted in transit and at rest.  
**NFR-12** Compatibility: Android 13+ at MVP. iOS support is a Phase 2+ decision.  
**NFR-13** Accessibility: OS-level text scaling, WCAG AA color contrast, and basic screen-reader labels on all interactive elements.  
**NFR-14** Internationalization: UI shall support Simplified and Traditional Chinese at MVP. English is a stretch.  
**NFR-15** Extensibility: Adding a new game variant shall touch only variant-specific modules (rules, renderer, parser), not core library / replay / export code.

# 6\. High-Level Design / Architecture

The system is structured as a layered \+ plugin architecture. Variant-agnostic logic (library, replay, share, OCR pipeline orchestration, CXA adapter) lives in the core layers; variant-specific logic (rules, board renderer, notation parser) is provided by per-variant plugins. Xiangqi is the first plugin; Western chess, Go, and Shogi are future drop-ins.  
The Domain layer holds a single **canonical model** (Game, Move, Position, Annotation). zhong shi ji pu, WXF, future PGN/SGF, CXA payloads, and OCR output are **adapters** that translate to/from the canonical model. No format dialect leaks into the Domain layer; this keeps the core small and makes adding a new format an isolated change.  
Plugin extensibility is **scoped**: a Variant plugin owns rules, renderer, and parser/serializer — and nothing else. Cross-variant generalization (e.g. Go's stones-on-intersections vs xiangqi's pieces-on-squares) is *not* solved at MVP; it will be addressed if/when a second variant is actually built.

## 6.1 System Diagram

1. Layers run top to bottom; arrows indicate runtime call direction (downward only \-- upper layers call lower, never the reverse). The variant plugin attaches at the Domain layer.  
2.   
3.   
4. \+--------------------------------------------------------------+  
5. |  PRESENTATION LAYER                                          |  
6. |  Board screen | Library | Replay | Capture (camera) | Share |  
7. \+--------------------------------------------------------------+  
8.                               |  
9.                               v  
10. \+--------------------------------------------------------------+  
11. |  APPLICATION LAYER (use-case orchestration)                  |  
12. |  Commands: NewGame, RecordMove, EndGame, AnnotateMove,       |  
13. |            ImportGame, ExportGame, OpenCxaGame, RecognizeOcr |  
14. \+--------------------------------------------------------------+  
15.                               |  
16.                               v  
17. \+--------------------------------------------------------------+  
18. |  DOMAIN LAYER (variant-agnostic core)                        |  
19. |  Game, Move, Position, Annotation, GameResult                |  
20. |  GameVariant interface (rules, renderer, parser)             |  
21. |  GameRepository interface                                    |  
22. \+--------------------------------------------------------------+  
23.         |                                          ^  
24.         v                                          |  
25. \+----------------------------+      \+-----------------------------+  
26. |  INFRASTRUCTURE LAYER      |      |  VARIANT PLUGINS            |  
27. |  Storage (SQLite \+ files)  |      |  XiangqiVariant             |  
28. |  OS Integration            |      |    \- rules engine           |  
29. |    (share sheet, picker,   |      |    \- board renderer         |  
30. |     camera, permissions)   |      |    \- 中式记谱 parser         |  
31. |  Network: CXA Adapter      |      |    \- WXF parser             |  
32. |  OCR Engine                |      |  (future) ChessVariant      |  
33. \+----------------------------+      \+-----------------------------+  
34. Notes on the diagram. Cross-cutting concerns (settings, telemetry, crash reporting, permissions, i18n**Presentation Layer.** The screens the user sees: Board (live entry, replay), Library (list of authored \+ imported \+ CXA games), Replay controls (forward/back/jump), Capture (camera and gallery for US-4), Share (export, send via OS share sheet). It owns no game logic \-- it dispatches user intent to the Application layer and re-renders from observed Domain state.  
35. **Application Layer.** The thin orchestration layer that turns UI intent into use-case calls. Each user action becomes one command: *NewGame*, *RecordMove*, *EndGame*, *AnnotateMove*, *ImportGame*, *ExportGame*, *OpenCxaGame*, *RecognizeOcr*. Commands coordinate Domain validation, Infrastructure persistence, and any external calls. They are also the testable seam for behavior tests.  
36. **Domain Layer.** The variant-agnostic core. Owns the data model (*Game*, *Move*, *Position*, *Annotation*, *GameResult*) and two key interfaces: the *GameVariant* interface (rules, board layout, notation parser) and the *GameRepository* interface (the contract Storage implements). The Domain layer never imports anything from Infrastructure or Variant Plugins \-- those depend on it, not the other way around. This is what makes the system pluggable.  
37. **Variant Plugins.** Each plugin implements *GameVariant* for one game. *XiangqiVariant* ships with MVP and provides the xiangqi rules engine, the 9x10 board renderer (with river and palace), and parsers/serializers for 中式记谱 and WXF. Future variants (Western chess in PGN, Go in SGF, Shogi in KIF) follow the same shape and require no changes to other layers.  
38. , schema migration, lifecycle/state recovery) are deferred \-- captured as backlog in section 1**Primary flow: a user records a move (US-1, US-3).**  
39. User taps the source square. Presentation captures the tap and asks the active GameVariant for legal destinations from that square. UI highlights them.  
40. User taps a destination square. Presentation calls the Application command *RecordMove(session, source, dest)*.  
41. Application calls Domain: *variant.validateMove(currentPosition, source, dest)* \-- the GameVariant plugin checks legality.  
42. If illegal, Application returns a rejection. Presentation surfaces feedback (FR-3) and does nothing else.  
43. If legal, Application constructs a *Move*, appends it to the in-memory *Game*, and asks Storage (via *GameRepository*) to persist immediately (FR-4, NFR-5).  
44. Storage writes the move to disk synchronously (write-ahead semantics so a crash mid-move loses at most one keystroke).  
45. Application updates the Game's *side-to-move* indicator. Presentation observes the state change and re-renders the board with the new position and updated turn indicator (FR-6).  
46. **Secondary flow: user ends the game (FR-5).**  
47. User taps "End Game" in Presentation. UI shows a result picker (Red wins / Black wins / Draw / Abandoned, plus optional reason).  
48. Application receives *EndGame(session, result, reason)*, updates *Game.result*, marks the game completed.  
49. Storage persists the final state. The game appears in the Library list as a finished game.

*1\. They will land in section 7 once promoted.*

## 6.2 Major Components

1. **Infrastructure Layer.** User browses CXA archive in Presentation; selects a game.  
2. Application calls *OpenCxaGame(id)*. Network layer's CXA Adapter checks the local cache; on miss, fetches from CXA and stores in cache (FR-20).  
3. Adapter returns raw notation bytes; Application asks the active GameVariant to parse them into a *Game*.

Game is loaded into the Replay screen as a read-only game (FR-13). Same Replay UI as for authored games.  
**Recovery flow (NFR-5).** On launch, the Application layer asks Storage for any Game with status \= IN\_PROGRESS. If one exists, the user is offered to resume; the Game opens at the highest persisted Move.sequenceNumber. Because every accepted Move is persisted transactionally before the UI confirms it (see *Primary flow* above), the resumed state is exactly the last user-confirmed move — no in-flight loss, no partial moves.

4. 

Adapters to everything outside the app process. Includes Storage (local persistence \-- SQLite for game metadata, file blobs for game content, see section 7.3), OS Integration (share sheet, file picker, camera, permission flows), Network with the CXA Adapter (HTTP client, response parser, offline cache), and the OCR Engine (on-device recognizer plus the post-processor that uses the active *GameVariant* to validate recognized moves). Each adapter is fakeable for tests.

## 6.3 Data Flow

**Tertiary flow: open a CXA game (US-7).**

# 7\. Detailed Design

## 7.1 Move Input UX

*Compare board tap, drag-and-drop, voice input, algebraic-notation keyboard. Which is primary? Which are optional?*

## 7.2 Data Model

*The data model is built in three passes: (1) identify entities, (2) define fields per entity, (3) resolve relationships and cardinality. This section currently contains pass 1 and the decisions blocking pass 2\.*

### 7.2.1 Entity Inventory (Pass 1\)

Entities derived by walking each functional requirement and user story and extracting the nouns the system must manipulate. **Entities** have identity and a lifecycle; **value objects** are pure data shapes with no identity of their own.  
**Core domain entities**

| Entity | Justified by | Role |
| :---- | :---- | :---- |
| Game | FR-4 (persist), FR-15 (open / rename / delete) | Central aggregate \-- owns the move list, metadata, result |
| Move | FR-2 (record by tap), FR-7 (replay navigation) | One ply, ordered within a Game |
| Annotation | FR-8 (text), FR-9 (evaluation symbols) | Text or marks attached to a Move (Game-level scope deferred \-- see 7.2.2 Q4) |
| Player | FR-14 (library lists players), FR-S1 (search by opponent, stretch) | Identifies who played each side |
| Tag *(stretch only)* | FR-S1 (search by opening / annotation text) | Free-form labels for search and grouping; build only when FR-S1 is committed |
| CxaGame | FR-13 (distinguish read-only), FR-19 (browse), FR-20 (cache) | Read-only game from the public CXA archive; has provenance |
| Scoresheet *(Phase 3\)* | FR-16 (photo input), FR-17 (recognize), FR-18 (correct) | Photo plus OCR result with per-move confidence |

**Value objects (no identity)**

| Value object | Justified by | Role |
| :---- | :---- | :---- |
| Position | FR-3 (legal-move validation requires current position) | Board state at a point; *storage decision pending (see 7.2.2 Q1)* |
| GameResult | FR-5 (user-set result \+ reason) | Winner plus reason (checkmate, resignation, time forfeit, etc.) |
| GameMetadata | FR-14 (library shows players, date, result, source) | Players, date, event, source \-- one bundle of descriptive fields on Game |
| GameStatus | *derived* from FR-5 (end game) \+ FR-4 (persist incomplete) \+ FR-13 (read-only flag) | In-progress, complete, abandoned, read-only \-- not directly required by any single FR but implied by the lifecycle |

**Type / registry (not user-created data)**

| Concept | Justified by | Role |
| :---- | :---- | :---- |
| GameVariant | FR-21 (pluggable rules / renderer / parser), Goal \#2 (extensibility) | Registered plugin (xiangqi MVP, future chess / Go); not a user-created entity |

**Punted \-- revisit if requirements expand**

| Candidate | Why deferred |
| :---- | :---- |
| **Variation tree** | Branches of moves for analysis; not in any committed FR. Defer until needed. |
| **Event** | Likely a string field on GameMetadata in MVP; promote to entity only if we need event-level queries. |
| **Library** | Not an entity \-- a query view over Games. |

### 7.2.2 Open Questions (Blocking Pass 2\)

These four decisions must be resolved before fields and relationships (passes 2 and 3\) can be written. Each implies trade-offs that ripple into 7.3 (Storage) and 7.1 (Move Input UX).

| *\#* | *Question* | *Trade-off* |
| :---- | :---- | :---- |
| ***Q1*** | *Should Position be stored per move, or computed on demand from initial position plus move list?* | *Stored: faster replay and seek, larger storage footprint per game. Computed: smaller files, slower jump-to-move on long games.* |
| ***Q2*** | *Should Player be an embedded string on GameMetadata, or a separate entity referenced by id?* | *Embedded: simpler, no reconciliation. Separate: enables "all games against X," but introduces typo and merge problems.* |
| ***Q3*** | *Is CxaGame the same entity as Game (with a source field), or a separate type?* | *Same: unified library and replay UI. Separate: cleaner read-only enforcement and provenance, but duplicated UI work.* |
| ***Q4*** | *Does Annotation attach only to a Move, or also to the Game as a whole (overall comment)?* | *Move-only: simpler model. Both: matches typical coach-review workflow (US-2) where overall remarks are common.* |

* ### 7.2.3 Resolutions to Open Questions

* Each resolution states the chosen answer, the why, and any new artifacts (entities, value objects, fields) it introduces.  
* **Q1 \-- Position storage: store per move.** Every *Move* carries the resulting *Position* after that move is played. **Why:** xiangqi games are short (typically 40-80 plies); per-move storage is cheap, replay seek is instant, and future analysis features (engine eval, branching) get a free index. If storage ever becomes a real concern, falling back to compute-on-demand is a localized change to the storage layer (7.3).  
* **Q2 \-- Player modeling: real entity.** *Player* is a first-class entity, not an embedded string on *GameMetadata*. **Why:** User explicitly wanted to support per-player metadata over time (rating, origin) and aliases for the same human under different strings. Reconciliation cost (typo-driven duplicates) is accepted; mitigation is fuzzy-match suggestions at input time, deferred to Phase 2\.  
* **Q3 \-- CxaGame vs Game: one entity, source discriminator.** A single *Game* entity carries a *source* field (*AUTHORED* or *CXA*) plus an optional *Provenance* value object (*{archiveId, fetchedAt, sourceUrl}*). Read-only enforcement (FR-13) is driven off the *source* field, not a separate type. **Why:** behaviorally identical (replay, annotate, share); attribution and read-only are extra fields, not extra behavior. One unified library and replay UI.  
* **Q4 \-- Annotation scope: both.** *Annotation* attaches to either a Move or a whole Game via a *target* field (*{kind: MOVE | GAME, ref: id}*). **Why:** US-2 (coach review) needs both per-move comments and overall remarks. Single Annotation entity with a target field keeps the model small.  
* **Implications for the entity inventory:**

* ### *CxaGame* is removed from the entity list \-- it is now expressed as *Game* with *source \= CXA*.

* ### *Provenance* is added as a new value object.

* ### *Annotation* gains a *target* field (handled in 7.2.4).

### 7.2.4 Pass 2 \-- Fields per Entity

For each entity, fields are listed with type, requiredness, and notes. *Stored* means persisted as-is; *derived* means computed at read time. Relationships are sketched here informally and will be made explicit in pass 3 (cardinality and ownership).  
**Player**

| *Field* | *Type* | *Required?* | *Notes* |
| :---- | :---- | :---- | :---- |
| *id* | *opaque id (UUID)* | *required* | *System-generated, immutable* |
| *name* | *string* | *required* | *Primary display string. May be a real name, handle, or "Anonymous"* |
| *aliases* | *string\[\]* | *optional (default empty)* | *Other strings that resolve to this player; used for fuzzy match (Phase 2\)* |
| *rating* | *integer* | *optional* | *Single number; rating system not modeled in MVP* |
| *origin* | *string* | *optional* | *Free text (region, club, country); no schema in MVP* |

*Player notes:* anonymity is achieved by typing "Anonymous" (or similar) into the *name* field; no special privacy mode in MVP. Fuzzy-match against *name \+ aliases* at input time is Phase 2 polish, not MVP.  
**Provenance** *(value object, attached to Game when source \= CXA)*

| *Field* | *Type* | *Required?* | *Notes* |
| :---- | :---- | :---- | :---- |
| *archiveId* | *string* | *required* | *CXA-side identifier of the source game* |
| *sourceUrl* | *string* | *optional* | *Deep link back to the CXA page, when available* |
| *fetchedAt* | *timestamp* | *required* | *When the cached copy was downloaded* |

**Move**

| *Field* | *Type* | *Required?* | *Notes* |
| :---- | :---- | :---- | :---- |
| *id* | *opaque id* | *required* | *Per-move identity within a Game* |
| *sequenceNumber* | *integer* | *required* | *Starts at 1; defines move order in Game.moves* |
| *side* | *enum (RED | BLACK)* | *required* | *Stored, not derived (avoids re-derivation bugs)* |
| *piece* | *enum (將/帥/車/馬/相/象/士/仕/兵/卒/炮/砲)* | *required* | *The piece type that moved* |
| *from* | *Square* | *required* | *Source coordinate (file \+ rank); not a Position* |
| *to* | *Square* | *required* | *Destination coordinate; not a Position* |
| *notation* | *string* | *required* | *Formal 中式记谱 / WXF text for this move; stored for fast export* |
| *resultingPosition* | *Position* | *required* | *Board state after this move (per Q1, store per move)* |
| *capturedPiece* | *enum (piece)* | *optional (null if no capture)* | *Stored for fast review and undo display* |
| *timestamp* | *datetime* | *optional* | *When the move was recorded; useful for telemetry and review* |

Move notes: Square (a coordinate) and Position (a full board snapshot) are distinct types \-- a Move's from/to are Squares; resultingPosition is a Position. Storage cost: roughly 80 bytes per move; an 80-ply game uses \~6 KB; a library of 1000 games is \~6 MB \-- negligible. Trade-off accepted: redundant data (notation and capturedPiece are derivable) in exchange for fast export and zero re-derivation bugs. The **canonical truth**, however, is still *from \+ to \+ variant rules*; on any conflict during read, the derived value wins and the stored copy is overwritten — stored fields are a cache, not authority.

**Game** *(central aggregate)*

| *Field* | *Type* | *Required?* | *Notes* |
| :---- | :---- | :---- | :---- |
| *id* | *opaque id* | *required* | *Stable identifier for the game* |
| *variant* | *enum (XIANGQI, ...)* | *required* | *Which GameVariant plugin owns the rules / parser / renderer (FR-21)* |
| *source* | *enum (AUTHORED | CXA)* | *required* | *Q3 resolution; drives read-only enforcement (FR-13)* |
| *provenance* | *Provenance* | *optional* | *Set only when source \= CXA* |
| *redPlayer* | *PlayerSnapshot* | *required* | *Snapshot of the Red player at game time (see PlayerSnapshot below)* |
| *blackPlayer* | *PlayerSnapshot* | *required* | *Snapshot of the Black player at game time* |
| *date* | *date* | *optional* | *When the game was played* |
| *event* | *string* | *optional* | *Free text (tournament name, "club night", etc.)* |
| *openingTag* | *string* | *optional* | *Free text opening label; structured tags deferred (Tag, stretch)* |
| *startingPosition* | *Position* | *required* | *Stored to allow custom starting positions (e.g. study endgames or middle games \-- see backlog)* |
| *moves* | *Move\[\]* | *required* | *Ordered list; order defined by Move.sequenceNumber* |
| *status* | *enum (IN\_PROGRESS | COMPLETE | ABANDONED)* | *required* | *Lifecycle state; transitions on FR-5 user-set result* |
| *result* | *GameResult* | *optional* | *Set when status transitions to COMPLETE* |
| *createdAt* | *datetime* | *required* | *Persistence timestamp* |
| *updatedAt* | *datetime* | *required* | *Last modification timestamp* |

*Game notes:* Player metadata is captured per-game (see PlayerSnapshot) so that updates to the master Player record do not retroactively change historical games. The flat metadata fields (date, event, openingTag) live directly on Game rather than in a separate GameMetadata value object \-- a pragmatic simplification with no functional impact.  
**PlayerSnapshot** *(value object, embedded on Game)*

| *Field* | *Type* | *Required?* | *Notes* |
| :---- | :---- | :---- | :---- |
| *playerId* | *reference to Player.id* | *required* | *Keeps the link for queries like "all games by this player"* |
| *name* | *string* | *required* | *Player's name as recorded at game time \-- immutable copy* |
| *rating* | *integer* | *optional* | *Player's rating at game time, if known \-- immutable copy* |

*PlayerSnapshot notes:* This pattern captures temporal data \-- the snapshot fields are immutable point-in-time copies, distinct from the live Player record they reference. Renaming or re-rating a Player has no effect on past games. For source \= CXA, snapshot fields come from CXA's authoritative data; for source \= AUTHORED, fields are filled in at game-creation time from whatever the user typed (or selected from existing Players via fuzzy match).  
Remaining entities to write up: Annotation, plus value objects Position, GameResult, GameStatus. (GameMetadata folded into Game per the flat-fields decision.) Stretch: Tag. Then pass 3 (relationships and cardinality).

### 7.2.5 Invariants

Invariants the model enforces at write time. Storage and Application layers reject any state that violates them.

| \# | Invariant |
| :---- | :---- |
| INV-1 | A Game has exactly one Variant; the field is immutable after creation. |
| INV-2 | Move.sequenceNumber values within a Game form a contiguous sequence starting at 1\. |
| INV-3 | Every appended Move is legal against the previous Position, as judged by the Game's Variant. |
| INV-4 | Move.side alternates strictly with sequenceNumber (RED on odd, BLACK on even) unless the Variant declares otherwise. |
| INV-5 | A Game with status \= COMPLETE has a non-null GameResult. |
| INV-6 | A Game with status \= IN\_PROGRESS has a null GameResult. |
| INV-7 | source \= CXA implies the moves list, startingPosition, and provenance are immutable. Only user-owned overlays (annotations) may be added. |
| INV-8 | source \= AUTHORED Games may be edited (rename, delete, annotate) but not retroactively rewrite past moves once persisted (see 7.2.6). |
| INV-9 | provenance is non-null iff source \= CXA. |
| INV-10 | A Move's resultingPosition equals applyMove(previous.resultingPosition, this) — kept consistent by construction, never accepted from input. |

### 7.2.6 State Machines

**Game.status**  
(created)  
   |  
   v  
IN\_PROGRESS \---- user sets result (FR-5) \----\> COMPLETE  
   |  
   \+---------- user marks abandoned \----------\> ABANDONED  
Transitions are one-way. There is no transition from COMPLETE or ABANDONED back to IN\_PROGRESS in MVP; a "continue this game" feature would create a new Game with the prior Game as startingPosition.  
**Game.source** (set at creation, immutable thereafter)

| Source | Created by | Editable surfaces |
| :---- | :---- | :---- |
| AUTHORED | NewGame command (US-1, US-3) | metadata (name, players, date, event), annotations, result, status |
| IMPORTED | ImportGame command (US-6) | annotations only; moves and metadata are read-only |
| CXA | OpenCxaGame command (US-7) | annotations only; moves, metadata, and provenance are read-only |

Note: this refines §7.2.3 Q3 by introducing a third source value (IMPORTED) so the read-only family is not collapsed into CXA alone.  
**Move editability**  
Within an AUTHORED, IN\_PROGRESS Game, the user may append a Move or undo the last (highest sequenceNumber) Move. Editing or deleting a non-tail Move is not allowed in MVP — it would force renumbering and would invalidate cached resultingPositions and notation strings. Re-recording from a mid-game point is modelled as starting a new Game with startingPosition \= the Position before the divergence.

## 7.3 Storage Layer

*SQLite vs file-based. On-disk format. PGN/WXF/中式记谱 read/write compatibility.*

## 7.4 Sync / Cloud Strategy

*Local-only? Optional cloud backup? Conflict resolution model.*

## 7.5 Engine Integration

*Bundled engine? Cloud analysis? Lazy-load? Battery considerations. (Out of scope at MVP.)*

## 7.6 Platform Specifics

*iOS vs Android. Native (Swift/Kotlin) vs cross-platform (Flutter/React Native/Kotlin Multiplatform). Tradeoffs.*

## 7.7 OCR Pipeline (Phase 3\)

*Capture flow, OCR engine choice, post-processing with rules validation, correction UI.*

## 7.8 CXA Integration (US-7)

*API/scrape strategy, caching, ToS considerations, fallback behavior.*

# 8\. Detailed Plan / Milestones

## Phase 1: MVP

*Core: board, move entry, save/load, basic library, single platform.*

## Phase 2: Polish & Public Games

*Annotations, evaluation symbols, CXA integration (US-7), second platform.*

## Phase 3: OCR & Sync

*Scoresheet photo recognition (US-4), cloud sync, optional engine.*

# 9\. Key Decisions & Trade-offs

## 9.1 Cross-platform vs Native

*Decision \+ reasoning \+ what we give up.*

## 9.2 Local-first vs Cloud-first

*Decision \+ reasoning.*

## 9.3 Move Input Modality

*Primary modality choice \+ reasoning.*

## 9.4 Variation Tree Representation

*Tree structure choice (recursive nodes vs flat with parent pointers vs PGN-style).*

## 9.5 OCR: On-device vs Cloud

*Decision \+ reasoning. Privacy, latency, battery, model size.*

## 9.6 Storage Format

*SQLite-only, file-only, or hybrid. Interop with standard notation files.*

# 10\. Alternatives Considered

*Other designs we explored and why we rejected them.*

# 11\. Risks & Open Questions

*Things that could go wrong, things we haven't decided yet, dependencies.*

* CXA API: does it exist publicly? What are the ToS for caching/redistribution?  
* Reference Android device for NFR-1 \-- placeholder Snapdragon 7-series; confirm.  
* Battery budget NFR-9 (5% per hour) is a guess until profiling.  
* iOS support timing (NFR-12).  
* **Architecture backlog (deferred from section 6, to be slotted into section 7):** variant registry / plugin loader, lifecycle and state recovery, OS permissions flow, settings & preferences, telemetry & metrics, crash reporting, storage schema migration, i18n resource bundle.  
* **Boundary decisions to settle (section 7):** annotations bundled with game vs separate stream; OCR output as candidate-draft vs direct game construction; library treatment of CXA games (unified vs separate view); export/import format catalog ownership.

Use-case backlog (deferred from data model 7.2): US-8 candidate \-- "Study from a custom position" (set up an arbitrary middle-game or endgame and play through variations). Surfaced by the decision to make Game.startingPosition a stored field (7.2.4); not yet a committed user story.

* **Invariant enforcement boundary.** Invariants (§7.2.5) must be enforced by the Domain layer, not the UI. Decide whether to enforce by construction (smart constructors, no setters) or by validation hook on persist; this affects how aggressively we can use plain data classes.  
* **Move-pair vs ply confusion in zhong shi ji pu / WXF.** The Glossary fixes the internal usage; importers/exporters must still translate to and from formats that group plies into rounds.  
*   
* 

# 12\. Metrics & Success Criteria

*How will we know the app is successful? Time-to-record-a-move, retention, export accuracy, crash-free rate.*

# 13\. Security & Privacy

*What data is stored? Cloud encryption? Account model? Data export/deletion.*

# 14\. Appendix / References

*中式记谱 spec, WXF spec, PGN spec (for other variants), related apps (天天象棋, 中国象棋大师, lichess mobile, Chessbase), prior art on chess scoresheet OCR.*  
