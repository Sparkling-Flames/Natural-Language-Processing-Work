# Q1. Design Philosophy

The Skill generates a social investigation for four to six players and a separate host. Players begin with different accounts of a shared incident. Talking to others lets them discover what happened; their decisions determine what happens next. A duty assignment tells a player where someone was expected to be, but a second piece of evidence may be needed to place that person there. Distinguishing these claims gives the group a reason to investigate.

We settle the hidden cause, motives, locations and chronology before drafting booklets. A witness receives what they could observe from their position. The host also knows which statements reflect misunderstandings and which are deliberate lies. Each clue then needs a time and a recipient. Writing these facts once in the host guide gives the model a compact reference while it produces several documents for different readers.

A short request to write a mystery leaves the model free to introduce decisive evidence in the final explanation. Our workflow instead asks how players could have reached that explanation before hearing it. It also asks whether the host can adjudicate objectives from things players actually do. These requirements matter across settings and need no external story database. A portable text instruction can guide a smaller instruction-following model, although our tests do not establish a model-size threshold.

# Q2. What Makes It Fun?

Each character needs something another person can help them understand and a reason to hesitate before asking. A player who can clear a colleague's name might also have to explain how they obtained the evidence. The player can disclose a fact, seek private confirmation, or risk another person revealing it first. Those alternatives give a conversation direction while leaving its words and outcome to the players.

A useful second-round clue changes the interpretation of something already on the table. Hearing an unidentified extension ring creates one question; learning where that extension terminates makes an earlier witness worth speaking to again. The Skill asks for complementary private information and staged evidence. When someone prefers to keep a secret, a later public clue can keep the investigation moving without forcing a confession.

The fixed truth and the final decision serve different purposes. Participants may agree about the cause of an accident and still disagree about whose account to publish. Personal objectives let a player win a concession, protect somebody or correct a public record even when the group chooses an outcome they dislike. The tests in Q6 examine whether the endings actually honour those choices.
# Q3. Game Concept and Theme Design

> **Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many**

This section defines the target game concept and design intentions that we want `SKILL.md v0.2` to realise when provided with our final submission input (`players: 5`, `setting: 一座因暴风雪封山的高山气象观测站`, `tone: 写实悬疑`). These points represent our architectural design intentions for how the setting, tone, and theme items should interact—not mandatory pre-written plot events or a post-hoc summary of a specific generated output.

* **Proposed Working Concept Title**: *Snowstorm at the Mountain Observatory* (《暴风雪夜高山观测站》)
* **Setting**: A high-altitude mountain meteorological observatory cut off from the outside world by a severe blizzard (`一座因暴风雪封山的高山气象观测站`).
* **Player Count and Roles**: Five player characters (`players: 5`) plus one independent DM.
* **Genre and Tone**: Realistic suspense (`写实悬疑`)—a closed-circle institutional and interpersonal investigation focused on operational accountability, hidden anomalies, and the practical cost of reporting what happened.
* **Central Premise**: While a blizzard severs physical transport and degrades external communications, an operational anomaly or crisis at the observatory forces the five snowbound personnel to audit their shift records, instrument logs, and emergency transmissions. As they compare accounts, they discover a troubling discrepancy: the records and physical traces suggest the presence or intervention of an apparent extra duty worker during a critical window, forcing everyone to confront who was actually on post, what happened during the storm, and the institutional and personal consequences of officially reporting the truth once the mountain reopens.
* **Intended Player Experience**: Players experience claustrophobic, grounded tension where technical routines and institutional protocols clash with personal self-preservation. Because the mountain observatory has strict spatial compartments (instrument rooms, radio room, living quarters, outdoor observation deck) and harsh weather constraints, every movement leaves physical or procedural traces. In early rounds, players rely on official duty logs to defend their alibis; in middle rounds, private cross-examinations expose gaps between formal rosters and actual presence; in the final phase, after piecing together the true sequence of events, the five players must weigh professional duty against personal loyalties when deciding how to file the official incident report.

### Intended Roles of the Three Theme Items

In accordance with Section II of `SKILL.md v0.2`, all three theme items carry clear narrative meaning, and at least two perform core structural functions across the timeline, clue system, and central puzzle:

1. **Duty Rota (`轮值表与职责序列`) — Structural Role (Timeline Baseline and Responsibility Boundary)**: In a mountain meteorological observatory, round-the-clock weather monitoring and equipment maintenance depend on a formal shift roster. The *Duty Rota* establishes the baseline temporal and spatial grid of who was assigned to which station at each hour, defines access permissions, and anchors initial alibis. Discrepancies between the formal rota and actual shift swaps or unlogged absences form the backbone of the timeline reconstruction.
2. **One Person Too Many (`多出的一人`) — Structural Role (Core Counting Paradox and Evidentiary Conflict)**: In an isolated station with a fixed headcount of snowbound personnel, *One Person Too Many* manifests as an apparent headcount mismatch—such as an extra set of tracks, over-consumed emergency rations or protective gear, an unrecorded assistant participating in an operation, or a double-counted shift signature—that directly challenges the reliability of institutional records and drives the central mystery.
3. **Unknown Number (`未知号码与未登记编号`) — Meaningful Trigger and Clue-Routing Role**: *Unknown Number* connects the isolated station's communications or inventory system to the crisis—manifesting as an unlogged incoming transmission, an unregistered equipment/archive serial number, or an unidentified call extension that prompts key character actions at a critical juncture and links disparate pieces of physical evidence across rounds.

Together, these three theme items belong naturally in the same snowbound observatory concept: the **Duty Rota** defines the expected institutional order, the **Unknown Number** introduces the anomalous signal or unrecorded identifier that disrupts routine operations, and **One Person Too Many** crystallises the resulting evidentiary contradiction between official logs and physical reality.

---

# Q4. Generation Workflow

`SKILL.md v0.2` organises generation into a strict validation gate followed by a six-stage sequential pipeline (Section III), producing a standardised five-part game package (Section V).


~~~text
Validate input → Interpret themes → Fix truth and timeline
  → Assign knowledge and objectives → Distribute clues and choices
  → Draft public and private materials → Check and repair → Deliver
~~~

The setting determines which movements, records and conversations are possible. The model first uses those constraints to choose an incident, then fixes the sequence of events and each person's relationship to it. From that account it assigns limited knowledge and objectives to the required number of players. These assignments determine which clues can initially be private, which should become public and which players have a reason to meet.

Once the release order is known, the model writes the host's instructions, separate character booklets and cards. The final explanation retraces the case through evidence the players have actually seen. If a necessary observation is missing, the model can release it earlier or narrow the conclusion. A change to timing must propagate to the affected witness, card and host instruction before delivery.
# Q5. How Do You Maintain Consistency?

Maintaining cross-document consistency across a game overview, a DM host guide, four to six first-person character booklets, a multi-round clue deck, and a multi-ending solution is the primary technical challenge of automated Jubensha generation. Here we distinguish between **design architecture** (how the workflow is structured to prevent contradictions from arising) and **documented specification behaviour** (the explicit checks and corrective procedures written into `SKILL.md v0.2`, noting that with an instruction-only LLM without external code execution, these checks operate as structured self-verification instructions rather than deterministic software assertions).

### 1. Proactive Consistency Mechanisms in the Original Workflow

Stages 2 through 5 establish preventive guardrails across twelve consistency dimensions:

* **Canonical Story Facts, Central Truth, Motive, and Mechanism**: Stage 2 Rule 1 mandates a single, unshakeable objective truth—fixing the incident cause, responsible actor(s), true motives, and complete mechanism before any character voice is written. Even across multiple endings (Section V Part 5), all already-occurred objective facts remain invariant; player choices alter only subsequent consequences and character fates.
* **Timeline Management and Character Locations**: Stage 2 Rule 2 establishes a unified spatiotemporal baseline specifying every character's actual position and actions at every key timestamp. Stage 5 Rule 2 requires identical timestamps, locations, physical traces, and causal logic wherever the same event is referenced across character booklets, clue cards, and DM notes.
* **Character Relationships, Knowledge, and Information Boundaries**: Stage 3 Rule 2 enforces strict opening information boundaries so that characters only know their own direct actions and local observations. Stage 2 Rule 3 and Section V Part 2 map out true character relationships alongside who knows what.
* **Deliberate Lies vs. Subjective Misunderstandings**: Rather than leaving contradictory statements ambiguous, Stage 2 Rule 3 explicitly separates objective facts, subjective misjudgements due to restricted perspective, and self-serving lies, requiring Part 2 (the DM Host Guide) to document a clear side-by-side comparison.
* **Clue Ownership, Red Herrings, and Spoiler Isolation**: Stage 4 Rule 2 tracks each clue's acquisition round, visible recipients, supported inference, and reliability classification (`客观真实`, `局部残缺`, `合理误导`, or `蓄意伪造`). Section V Part 2 keeps the reliability labels and analytical solutions inside the DM's master table, while Part 4 presents only the raw, unlabelled clue descriptions to players so red herrings remain fair without leaking the solution.
* **Cross-Checking and Final-Solution Verification**: Section IV checks that no character booklet states information impossible to obtain at that time and location, and Section V Part 5 requires the Final Solution to trace an explicit reasoning chain showing how player-visible clues and testimony exchanges lead to the unique truth.

### 2. Roles of the Original Five-Point Checklist and Two Newly Added Verification Rules

Section IV (`主线一致性检查清单`) defines five targeted internal checks: (1) *Input and Theme Fulfilment Check*, (2) *Spatiotemporal and Testimony Compatibility Check*, (3) *Core Puzzle Alternative Explanation Check*, (4) *Participation and Anti-Stall Check*, and (5) *Unique Ending Adjudication and Player-Count Adaptation Check*. Importantly, Section IV prohibits printing a self-evaluation table to players and focuses alternative-explanation checking strictly on the core puzzle rather than exhausting trivial edge speculations.

During iterative refinement of the specification into `SKILL.md v0.2`, we embedded two concrete operational verification procedures inside Section IV to address recurring LLM failure modes in quantitative consistency and endgame resolution:

1. **Visible-Fact Arithmetic and NPC Headcount Verification (Added to Check 2 — Spatiotemporal and Testimony Compatibility)**:
   * *Documented Rule*: `"对支撑核心谜题的人数、年份或时长，用玩家可见事实实际算一遍；人数统计须包含该范围内的 NPC。"` (For headcounts, years, or durations that underpin the core puzzle, actually calculate them once using player-visible facts; headcount tallies must include any NPCs within that scope.)
   * *Structural Role*: Particularly for Theme Set 15 (*Duty Rota*, *Unknown Number*, *One Person Too Many*), core puzzles rely on shift durations, roster rotations, and personnel counts. LLMs frequently assert in the solution that "there was one extra person" while forgetting to include an on-site NPC (or miscounting overlapping shift intervals) in the player-visible evidence. This rule instructs the model to verify the arithmetic exclusively from facts visible to players, explicitly counting in-scope NPCs.
2. **Split-Vote Dry-Run and Non-Coercive Narration Verification (Added to Check 5 — Unique Ending Adjudication and Player-Count Adaptation)**:
   * *Documented Rule*: `"带入一种意见分裂但仍触发结局的合法选择，核对朗读文本和个人目标结算；旁白不得替未同意者签字、公开或表态。"` (Substitute a valid split-opinion choice that still triggers an ending to verify the read-aloud ending text and personal objective settlements; the narration must not sign, disclose, or declare a stance on behalf of dissenting players.)
   * *Structural Role*: In games with 4, 5, or 6 players, majority-vote or threshold endings often trigger when one or two players dissent or refuse to cooperate. LLMs commonly write monolithic ending epilogues asserting that *"everyone agreed to sign the joint report"* or *"all staff publicly confessed,"* which directly contradicts the actions of dissenting players and corrupts their personal objective scoring. Coupling a split-opinion dry run with a ban on coercive narration ensures that voting thresholds match the actual `players` count and that read-aloud scripts and objective settlements remain valid even under divided player decisions.

### 3. Revision Protocol When a Contradiction Is Detected

Under Stage 6 Rule 2 and Section IV Check 3, when the pre-output audit detects a timeline conflict, an uneliminated alternative explanation, a missing evidentiary link (where required proof exists only in the DM solution), or an incompatible voting threshold, the Skill specifies a synchronous correction procedure: the model must either amend the Stage 2 DM Fact Draft, insert a new player-accessible clue into Stage 4, or narrow the conclusion players are required to prove, and then synchronously update all affected Character Booklets (Part 3), Clue Cards (Part 4), and DM Host/Solution sections (Parts 2 and 5) before outputting the final game.

# Q6. Evaluation and Failure Analysis

We evaluated the generated texts against the assignment rubric. For B1 and B2 we traced the three themes into events or decisions and checked the requested roles and material types. For B3 and B4 we reconstructed the main count or chronology from player-visible evidence. For B5 and B6 we examined who could act on each discovery and whether the ending remained consistent with those actions. These are desk assessments. We did not measure enjoyment, completion time or success rates at a live table.

**Baseline.** One four-player warm-drama ferry input produced two distinct games. In *Please Let Number Five Finish*, the extra participant listened to four children's broadcasts. The old internal line lets the players choose a private conversation or a public broadcast. The player who wrote the message controls its audience. One weakness is that the facilitator is instructed to ask for her preference even though asking that question is another player's personal objective. In the Argon baseline, *The White Gull's Last Night Crossing*, the captain personally opens the investigation. Adding the captain to the four player characters and the concealed passenger gives six people on board. The mystery calls the concealed passenger the fifth. Another inconsistency concerns the reporter, aged nine in 1989 and twenty-seven in 1999. Finally, three affirmative votes can unlock a scene in which the text has all four sign. The player who dissents can therefore hear the facilitator announce the opposite of their decision.

**Revision and retest.** The original checklist asked about positions and voting thresholds. It did not explicitly require counting an NPC standing beside the players, or tracing a dissenting ballot into the words read aloud. These omissions are plausible explanations for the errors. We added the two operations described in Q5, kept the four input fields and tested the same ferry input again. In the new ferry game, the host counts the captain and four players as five. A second passage through the turnstile while moving a picture frame explains the sixth count. A name on the roster and an obsolete extension provide other characters with independent reasons to revisit their accounts. The public ending needs at least three signatures and three permissions to show keepsakes; the alternative covers a two–two split. Reviewing the actions separately makes disagreement possible even when the players share an affectionate motive. The game provides no matched test of the earlier age contradiction. This is one newly generated story, so the difference does not establish a causal effect of either instruction.

**Six-player light comedy.** In the zoo, an extra gate event, a missing presentation basket and a disguised call supply an immediate reason to question colleagues before the inspection. Cards 201 and 202 connect a short, tailed heat source to fur and food in a vet's pocket. Other evidence puts the basket's disappearance before the supposed intruder's arrival. The two discoveries correct different accusations. All six players receive booklets, and the three-ending rule distinguishes a failed identification from an evenly split vote after a successful investigation. In the majority concealment ending, the narration attributes signatures to supporters. Turning the basket into a broccoli wig for the alpaca keeps the comic tone tied to the evidence. The failed-investigation ending is less careful: it describes all six struggling with the raccoon even though a minority could have identified it correctly.

**Five-player realistic suspense.** In the submitted observatory game, a sixth sleeping bag, missing diesel and the unregistered number 099 connect an injured visitor with a dispute over an earlier shift record. Five players have distinct roles in sheltering the visitor, covering a shift, investigating the terminal or deciding what to report. Card 204 allows the group to find the visitor before the reveal, even if someone keeps quiet. The bulk air reading gives a weak initial estimate of occupancy; the bag, heating arrangements and direct discovery carry more evidential weight. The two outcomes assign the station's scarce resources differently, and a three–two decision leaves dissenters free of implied endorsement. One settlement remains inconsistent: the host makes the engineer's success conditional on correctly identifying the replacement worker as well as reaching ending one, while the ending summary labels the engineer successful outright. This residual failure is preserved in the submitted output.

**Scope.** These are three distinct inputs covering four, six and five players and all three supported tones. Changing several fields together tests realistic combinations but cannot isolate the effect of tone or group size. The final three evaluated responses came from independent requests to the configured gateway for gemini-4-argon. After delivery errors on long requests we used a common compact presentation instruction and an output cap of 7,800 tokens, archived alongside the inputs. Each case has five material sections. The observatory development notes and other games were excluded from the generation requests. The gateway reports the model identifier; its internal routing and model size were not independently verified. Portability to a model of known size remains untested.

# Q7. Skill Usage Guide

This guide provides complete instructions for running the Jubensha Automatic Generation Skill (`SKILL.md v0.2`) with any general-purpose instruction-following LLM (~70B parameters or fewer) without requiring external code, plugins, web access, or group intervention.

### 1. Skill Directory Structure

The submitted Skill directory is completely self-contained and uses only pure-text Markdown:

```text
jubensha-generation/
└── SKILL.md
```

No `references/` or `assets/` subdirectories are required because all validation rules, theme integration principles, the six-stage generation workflow, the five-point consistency checklist, and the five-part output templates are consolidated directly inside `SKILL.md`. The generator requires no executable code, retrieval or tools. The evaluation harness sends its text to a model.

### 2. Documented Input Contract

The Skill accepts a structured text input containing four fields (`theme_items`, `players`, `setting`, and `tone`). Before generating any story content, the model validates the input against Section I of `SKILL.md`:

| Field Name | Required / Optional | Accepted Values / Value Types | Default / Missing or Invalid Behaviour |
| :--- | :--- | :--- | :--- |
| `theme_items` | **Required** | A list consisting of the three official Set 15 English phrases: `Duty Rota`, `Unknown Number`, `One Person Too Many` (in any order). | **No default.** If missing, incomplete, or containing any other phrases, generation stops immediately and prompts the user to provide the complete Set 15 theme items. |
| `players` | **Required** | Integer: `4`, `5`, or `6` (representing player characters; the independent DM is counted separately and does not occupy a player slot). | **No default.** If missing or outside `{4, 5, 6}`, generation stops immediately and asks the user to specify one of the three valid integers. |
| `setting` | **Required** | Non-empty brief scene description text specifying the concrete spatial setting and historical/era context. | **No default.** If missing or blank, generation stops immediately and asks the user to supply a specific scene description. |
| `tone` | **Optional** | Exact Chinese string from the three supported values: `写实悬疑` (realistic suspense), `温情剧情` (warm drama), or `轻喜剧` (light comedy). | **Default: `写实悬疑`**. If omitted or left blank, the Skill automatically defaults to `写实悬疑`. If any value other than `写实悬疑`, `温情剧情`, or `轻喜剧` is provided, generation stops immediately and asks the user to choose from the three valid values. |

**One-Pass Validation Rule**: If multiple fields are missing or invalid simultaneously, the Skill lists all required corrections in a single prompt and waits for valid input. Once a valid input is provided, the Skill executes the entire workflow and outputs the complete five-part game package in one pass without asking for step-by-step confirmation.

### 3. Complete Example Input (Final Submission Input)

To run the Skill, provide the full text of `SKILL.md` as the system prompt (or initial instruction block) followed by a structured user input block adhering to the contract above:

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
players: 5
setting: 一座因暴风雪封山的高山气象观测站
tone: 写实悬疑
```

For the evaluated final run, the separate presentation instruction was: 用紧凑中文输出，每份角色本约150字，全套约2500个汉字。保留全部五部分、线索卡全文和结局判定。 The verbatim request is supplied with the final game. To test an unseen variation, the teaching team may change `players` (to `4`, `5`, or `6`), replace `setting` with any non-empty spatial/era description, and either omit `tone` (triggering the `写实悬疑` default) or set `tone` to `写实悬疑`, `温情剧情`, or `轻喜剧`, while keeping the three `theme_items` (`Duty Rota`, `Unknown Number`, `One Person Too Many`).

### 4. Expected Output Structure

For every valid input, the Skill outputs a single comprehensive Markdown document containing five sequential parts (Section V of `SKILL.md`):

1. **第一部分：无剧透游戏概览 (Part 1: Spoiler-Free Game Overview)**: Game title, setting, overall tone, public background, opening incident triggering the investigation, and the list of `players` characters (name, public identity, one-sentence spoiler-free summary).
2. **第二部分：DM 主持手册 (Part 2: DM Host Guide)**: Full background and chronological fact timeline (integrating the Stage 2 Fact Draft and contrasting objective facts, character misunderstandings, and deliberate lies), hosting flow and stage control (icebreaker, round progression, discussion prompts, and anti-stall hints), master clue distribution and analysis table (timing, conditions, recipients, reliability tags, and inference parsing), and endgame decision and ending/objective adjudication rules.
3. **第三部分：独立角色本 (Part 3: Independent Character Booklets)**: Exactly `players` self-contained character booklets, each including public identity, relationships, opening known experiences, concealable secrets, verifiable personal objectives, action suggestions, and priority targets to question.
4. **第四部分：线索与证据 (Part 4: Clues and Evidence)**: Player-facing clue cards organised by round or search area, showing only clue ID, name, and objective visible description (strictly stripped of reliability labels, red-herring warnings, or solution explanations).
5. **第五部分：DM 最终解答 (Part 5: DM Final Solution)**: Full truth and mechanism replay (connecting motives, timeline, and the three theme items), core reasoning chain (demonstrating how visible clues and testimony exchanges rule out the primary alternative explanation), and multi-ending scripts with complete personal objective settlement rules for at least two reachable endings.

### 5. Practical Usage Instructions, Known Limitations, and Unsupported Inputs

* **Output Token Capacity**: Because the Skill generates a complete five-part game package in a single response, set the model's maximum output token limit (`max_tokens`) as high as the platform permits (ideally enough tokens for all five sections) to avoid mid-output truncation.
* **Known Limitations**: Because the Skill operates purely via prompt instructions on a general-purpose LLM (~70B parameters or fewer) without external calculators or symbolic verifiers, its adherence to Section IV's arithmetic and split-vote checks relies on the underlying model's instruction-following fidelity within a single generation pass.
* **Unsupported Inputs**: The Skill explicitly rejects theme sets other than Set 15 (`Duty Rota`, `Unknown Number`, `One Person Too Many`), player counts outside `4`, `5`, or `6`, empty `setting` strings, and `tone` strings outside the exact Chinese set `{写实悬疑, 温情剧情, 轻喜剧}` (including English tone strings or unsupported genres).



