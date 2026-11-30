# Group Assignment: Design an LLM Skill for Generating a Jubensha-Style Role-Playing Game

## 1. Assignment Overview

In this group assignment, you will design an **LLM Skill that generates a complete Jubensha-style role-playing game (剧本杀) for 4-6 players**.

For this assignment, a **Jubensha-style role-playing game** is a scripted social game in which each player takes the role of a character, receives private information, interacts with other players, and gradually uncovers a central truth, conflict, hidden relationship, past event, or other important part of the story.

The game should give players reasons to talk, question one another, exchange information, form suspicions, make decisions, and gradually build a fuller understanding of what has happened.

Your Skill should be able to generate a complete playable package from a structured user input.

In short, your group will submit:

1. a report explaining your Skill design, generation workflow and evaluation;
2. a Skill directory containing only `SKILL.md`, and optionally `references/` and `assets/`;
3. one complete input and the full game generated from that input.

The teaching team will also run your Skill on a new valid input using the same three theme items.

You will:

1. choose one set of three theme items from the list provided in this brief;
2. turn those three items into a specific game concept;
3. decide what input your Skill accepts;
4. design a reusable generation workflow;
5. create the Skill using `SKILL.md` and, where useful, supporting `references/` and `assets/`;
6. use the Skill to generate one complete 4-6 player game;
7. test and evaluate the Skill using several inputs;
8. submit the Skill, your report, the final input, and the complete generated game.

The game may be:

- suspenseful;
- comic;
- emotional;
- dramatic;
- poetic;
- fantastical;
- science-fictional;
- or a mixture of styles.

Every generated game must, however, contain a clear **central truth, hidden structure, core conflict or unresolved event** that players can gradually discover or understand through play.

## How the Game Is Played

For this assignment, a Jubensha-style game is a **guided tabletop role-playing game** for 4-6 players.

Each player takes the role of one character and receives a character booklet containing information such as:

- who the character is;
- their background and relationships;
- what they know at the beginning of the game;
- private information or secrets;
- personal goals;
- information that they may choose to reveal or hide.

Players read their own material, speak to one another in character, exchange information, ask questions, make accusations, form alliances, and make decisions as the story develops.

Different players should know different things. No single player should have access to the complete story at the beginning.

The game develops through a number of stages or rounds. New information, events or clues may be introduced as the game progresses. Players use what they learn from the game and from one another to decide what to do next.

### The DM

Every generated game must include a **DM (Dungeon Master / Game Master)** role.

The DM is not one of the 4-6 player characters.

The DM has access to the complete game information and is responsible for running the game. The generated DM guide should tell the DM:

- the full background and hidden truth of the story;
- the intended order of major events;
- what information each character knows;
- when new clues or events may be introduced;
- how to respond to important player decisions;
- how different story branches can be triggered;
- how to determine the ending of the game.

The DM may control the timing of events and may choose between different story branches according to what the players have done during the game.

---

## Design Requirement: Multiple Endings

The generated game should support **multiple possible endings** rather than forcing every play-through towards exactly the same result.

The central truth of the game should remain fixed and logically discoverable. Multiple endings should change the consequences of player choices, the success or failure of personal objectives, alliances, punishments, reconciliations, sacrifices, or final outcomes. They should not make the core facts arbitrary.

Different endings may be triggered by:

- decisions made by players;
- information that is revealed or kept secret;
- alliances between characters;
- accusations;
- completion or failure of personal objectives;
- choices made by the DM in response to player actions.

The branches do not need to create completely different stories from the beginning. They may share the same main storyline and diverge at important decision points.

Each player character should also have one or more **personal objectives**.

A good ending for one character may therefore be different from a good ending for another character.

For example, one character may want to:

- expose the truth;
- protect another character;
- hide a secret;
- recover an important object;
- repair a relationship;
- gain power or status;
- avoid being blamed;
- persuade another player to make a particular decision.

At the end of the game, the DM should be able to determine which characters have achieved their objectives.

This means that the game may have:

- one winner;
- several winners;
- different winners under different endings;
- or, where appropriate, no clear winner.

The Skill must provide the DM with clear rules or guidance for deciding:

1. which story ending has been reached;
2. which personal objectives have been achieved;
3. which player or players have achieved a successful outcome.

Your submitted game will be assessed.

Your Skill will also be tested using a **new input prepared by the teaching team**. The new input will use the same three theme items selected by your group, but one or more other supported input fields may be changed.

The purpose of this second test is to assess whether your Skill can generate a new, coherent game when the input changes.

---

# 2. What Counts as an LLM Skill?

For this assignment, an LLM Skill is a reusable collection of instructions and supporting text resources that guide an LLM through a complex task.

Your submitted Skill must use the following directory structure:

```text
your-skill-name/
├── SKILL.md
├── references/      # optional
└── assets/          # optional
```
`SKILL.md` is required.

`references/` and `assets/` are optional.

No other directories or executable components are permitted.

`assets/` may contain static non-executable resources, such as Markdown templates, example tables, style guides or static images. If an image is included, the Skill must also provide enough text description for a text-only LLM to use the resource. `assets/` must not contain executable code or files that require external software to run.

---

## 2.1 What you are allowed to use

Your Skill may contain:

- Markdown instructions;
- generation workflows;
- checklists;
- examples;
- reusable templates;
- output specifications;
- story-design guidance;
- consistency-checking guidance;
- reference material;
- reusable character templates;
- host-guide templates;
- clue templates;
- other static text resources.

---

## 2.2 What you are NOT allowed to use

Your Skill must not contain or depend on:

- Python scripts;
- JavaScript;
- shell scripts;
- executable code of any kind;
- external tools;
- APIs;
- plugins;
- MCP servers;
- external databases;
- web browsing;
- external retrieval systems;
- model-specific tools;
- platform-specific agent functions.

All information required to use the Skill must be contained in:

1. the submitted Skill directory; and
2. the user input.

If the Skill cannot be run during marking, the group will receive **0 marks for A. Skill Design and Report**.

Using any prohibited functionality listed above counts as the Skill being unable to run. This includes cases where the Skill depends on scripts, tools, APIs, plugins, web browsing, external retrieval, model-specific functions, or any other disallowed component.

---

## 2.3 Model portability

Your Skill must be designed to work with **general-purpose instruction-following LLMs of approximately 70B parameters or fewer**.

The Skill must not rely on features that are unique to one model provider.

For example, the Skill must not require:

- a particular ChatGPT feature;
- a particular Claude feature;
- a particular DeepSeek feature;
- a particular Doubao feature;
- a proprietary tool;
- a proprietary API;
- a specific model-specific function.

The Skill should still be usable when the underlying LLM is changed.

The aim is to design the **Skill**, not to exploit a feature of one particular platform.

---

# 3. Choose One Theme Set

Each group must choose **one** of the following 15 theme sets.

You must use all three items from the selected set.

You must clearly state your selected set in **Q3 of your report**.


> 1. **Canteen Lady / Artificial Satellite / Guilt**
> 2. **Morning Exercises / Dinosaur / Repeat Player**
> 3. **Form Teacher / Magician / Hiccups**
> 4. **Halls of Residence / Hotpot Soup Base / Unemployment**
> 5. **Flag Bearer / Octopus / Social Anxiety**
> 6. **Graduation Photo / Migrating Birds / Being Late**
> 7. **School Rooftop / Old Postbox / Looking Back**
> 8. **Evening Study / The Smell of Earth after Rain / Unsent**
> 9. **Running Track / Star Chart / Forgiveness**
> 10. **Chalk / Sea Salt / Blank Space**
> 11. **The Classroom at the End of the Corridor / Candle / Double**
> 12. **Transfer Student / Pendulum / An Apology Owed**
> 13. **School History Museum / Empty Picture Frame / Unspoken Understanding**
> 14. **Student Union / Broken String / The Silent Majority**
> 15. **Duty Rota / Unknown Number / One Person Too Many**

---

# 4. Theme Integration

All three theme items must play a meaningful role in the game.

Simply mentioning all three items is not enough.

For example, imagine that the theme items were:

> clock / jellyfish / inheritance

A weak use of the themes would be:

- there is a clock in the room;
- there is a picture of a jellyfish on the wall;
- the motive is inheritance.

The first two items are only decorations.

A stronger design would be:

- the clock was deliberately altered and is essential to reconstructing the timeline;
- jellyfish toxin is connected to the central incident;
- inheritance creates the main conflict and provides a motive.

At least **two of the three theme items must have a structural role** in one or more of the following:

- the central plot;
- the central incident or mechanism;
- the motive;
- the timeline;
- the clue system;
- character relationships;
- character secrets;
- the final solution.

The third item must still have a clear and meaningful purpose.

---

# 5. Design Your Own Input

Your group must decide what information the user provides to the Skill.

The three selected theme items must always be part of the input.

You may define other input fields.

For example:

```text
Theme items:
Number of players:
Setting:
Historical period:
Tone:
Difficulty:
Expected playing time:
Special requirements:
```

You may use a completely different structure.

Possible input fields include:

- number of players;
- setting;
- historical period;
- genre;
- tone;
- difficulty;
- expected playing time;
- number of clues;
- required character types;
- forbidden story elements;
- supernatural or non-supernatural setting;
- type of ending;
- level of humour;
- type of central conflict;
- special constraints.

You are responsible for designing an input that gives the user useful control over the generated game.

---

## 5.1 Your Input Contract

You must clearly document your **input contract**.

For every input field, state:

- the field name;
- what it means;
- whether it is required or optional;
- what type of value it accepts;
- what the Skill should do if the field is missing.

For example:

```text
Field: number_of_players
Required: yes
Accepted values: 4, 5 or 6

Field: tone
Required: no
Accepted values: free-text description
Default behaviour: use a serious suspense tone if no value is given
```

The teaching team will use your documented input contract when preparing the unseen test input.

We will not test the Skill using an input type that your documentation explicitly says is unsupported.

However, we may change **any field that your Skill claims to support**.

---

# 6. Required Generated Output

Your Skill must generate a complete Jubensha-style game for **4-6 players**.

The output must contain enough information for the game to be understood and played.

The exact file organisation is your design decision, but the generated game must contain the following information.

---

## 6.1 Game Overview

The game overview must include:

- title;
- setting;
- basic background;
- central incident;
- list of player characters;
- overall tone.

---

## 6.2 Host Guide

The host guide must explain how the game is intended to run.

It must include:

- the starting situation;
- the suggested stages or rounds;
- how information is introduced;
- when important clues are revealed;
- any special rules;
- how the final accusation or reveal works.

---

## 6.3 Character Booklets

There must be one character booklet or character section for every player.

Each player must have a meaningful role.

Character material should contain, where relevant:

- public identity;
- background;
- relationships;
- private information;
- secrets;
- personal objectives;
- knowledge available to that character;
- information that should remain hidden;
- reasons to interact with other players.

A character should not exist only to increase the player count.

---

## 6.4 Clues and Evidence

The game must contain a clear system of clues or evidence.

For each important clue, the generated material should make clear:

- what the clue is;
- when it becomes available;
- who has access to it;
- what information it supports;
- whether it is reliable, incomplete, misleading or deliberately false.

Red herrings are allowed.

However, a red herring must remain logically compatible with the final solution.

---

## 6.5 Final Solution

The final solution must clearly identify:

- the central truth;
- the responsible person, responsible force or hidden cause, where applicable;
- the motive, reason or underlying conflict;
- the method, mechanism or sequence of events;
- the relevant timeline;
- the role of the major clues;
- how the clues lead to the intended conclusion.

The solution must not depend on essential information that is never available to the players.

---

# 7. The Main Technical Challenge: Consistency

Generating several connected documents is difficult because LLMs can introduce contradictions.

A strong Skill must therefore contain a deliberate strategy for maintaining consistency.

The Skill should establish important facts **before** generating detailed character material.

Important canonical facts may include:

- responsible person, responsible force or hidden cause;
- affected character or central target, where applicable;
- motive, reason or underlying conflict;
- method, mechanism or sequence of events;
- time of the central incident;
- location of the central incident;
- important events;
- character locations;
- character relationships;
- character secrets;
- clue ownership;
- what each character knows;
- what each character does not know.

The Skill should then use these facts when generating the rest of the game.

---

## 7.1 Consistency checking

Your Skill must include a final consistency-checking stage.

An instruction such as:

> Check that everything is consistent.

is not sufficient.

The Skill must tell the model **what to check**.

For example:

- Is there exactly one intended central truth?
- Is the timing of the central incident consistent everywhere?
- Are character locations compatible with the timeline?
- Can every important event actually happen in the stated order?
- Does any character know information they could not reasonably know?
- Are deliberate lies intentionally designed as lies?
- Are accidental contradictions removed?
- Are all essential clues available to players?
- Does the solution explain all major clues?
- Does the solution rely on information found only in the solution itself?
- Are red herrings compatible with the true timeline?
- Are the three theme items used consistently?
- Are all character booklets compatible with the host guide?
- Are all character booklets compatible with the final solution?

Your design should also explain what happens when a problem is discovered.

---

# 8. Report Requirements

Your report must contain **Q1–Q7** below.

Use the exact question numbers in your report.

Suggested report length: **2,500-4,000 words**, excluding the generated game.

---

# Q1. Design Philosophy

Explain the design philosophy behind your Skill.

Answer the following questions:

- What type of Jubensha-style game is your Skill designed to generate?
- What design principles guided your Skill?
- What information does the Skill establish before writing the final story?
- Why is your chosen generation order useful?
- How does your Skill deal with a complex long-form generation task?
- How does your Skill go beyond a simple prompt such as:

> Write a mystery game for five players.

This section is about **Skill design**.

Do not use this section simply to describe your final game.

---

# Q2. What Makes It Fun?

Explain what makes games produced by your Skill interesting to play.

Do not write only:

> The story is exciting.

or:

> The characters are interesting.

Explain the actual design features that create player engagement.

You may discuss:

- multiple plausible suspects;
- asymmetric information;
- hidden relationships;
- personal secrets;
- individual objectives;
- conflicting objectives;
- clue trading;
- unreliable testimony;
- false assumptions;
- red herrings;
- competing interpretations of evidence;
- character conflict;
- accusation and defence;
- staged revelations;
- player decisions;
- twists supported by earlier clues.

Explain how your **Skill repeatedly creates these features**, rather than how they appear only in your submitted example.

---

# Q3. Game Concept and Theme Design

At the start of this section, state clearly which theme set your group selected.

Use this format:

> **Selected Theme Set: 9 — Running Track / Star Chart / Forgiveness**

You must then turn the three theme items into a **specific Jubensha-style game concept**.

This section defines what you want the Skill to generate from your final input.

It is **not** a summary of the story that the LLM eventually produced.

Include:

- proposed title;
- setting;
- genre;
- central premise;
- tone;
- intended player experience;
- the intended role of each of the three theme items;
- the main idea that makes this game distinctive.

Explain clearly why the three theme items belong in the same game.

At least two of the theme items must have a structural role in the plot, clue system, relationships, timeline or solution.

---

# Q4. Generation Workflow

Explain exactly how your Skill generates the game.

You should provide a flowchart or other clear workflow diagram.

For example:

```text
Read user input
      ↓
Interpret the three theme items
      ↓
Create the central hidden truth
      ↓
Fix the central truth, motive and mechanism
      ↓
Create a canonical timeline
      ↓
Create characters and relationships
      ↓
Assign secrets and private information
      ↓
Design clues and red herrings
      ↓
Allocate information to players
      ↓
Generate character booklets
      ↓
Generate host material
      ↓
Run consistency checks
      ↓
Produce final package
```

You do not have to follow this example.

Your workflow must reflect your own Skill design.

Explain:

- what is generated at each stage;
- what information is carried forward;
- why the order matters;
- which later stages depend on earlier stages.

---

# Q5. How Do You Maintain Consistency?

Explain the specific mechanisms used by your Skill to prevent contradictions.

Your answer must cover:

- canonical story facts;
- central truth, motive and mechanism;
- timeline management;
- character locations;
- character relationships;
- character knowledge;
- information boundaries;
- clue ownership;
- deliberate lies;
- red herrings;
- final-solution checking;
- cross-checking between character booklets.

Explain what the Skill does when it detects a contradiction.

Do not describe consistency only as a general aim.

Describe the actual procedure used by your Skill.

---

# Q6. Evaluation and Failure Analysis

You must test and evaluate your Skill.

Do not evaluate only the final game that you submit.

Run the Skill using at least three different inputs that follow your own input contract.

Your tests should include meaningful variation.

For example:

- different player counts;
- different settings;
- different tones;
- different difficulty levels;
- different special requirements;
- difficult combinations of constraints.

Your evaluation must include at least one output that contains a noticeable problem.

Do not remove failed generations from the report.

For important failures, explain:

1. the input;
2. what went wrong;
3. why you think it happened;
4. what you changed in the Skill;
5. whether the change improved later generations.

Evaluate your outputs using the assessment criteria in Section 11.

Your evaluation should therefore consider:

- theme integration;
- constraint following;
- completeness;
- logical consistency;
- solvability;
- fairness;
- playability;
- player engagement;
- narrative coherence.

The purpose of this section is to demonstrate an iterative process:

```text
Design
   ↓
Generate
   ↓
Evaluate
   ↓
Identify failures
   ↓
Revise the Skill
   ↓
Generate again
```

---

# Q7. Skill Usage Guide

Explain exactly how another person should use your Skill.

The teaching team must be able to run the Skill using this section without contacting your group.

Include:

- Skill directory structure;
- required input fields;
- optional input fields;
- accepted values or value types;
- default behaviour;
- one complete example input;
- expected output structure;
- known limitations;
- unsupported input;
- any important instructions for using the Skill correctly.

Your input contract must be clear enough for the teaching team to create a new valid input.

---

# 9. What You Must Submit

Submit the following three items.

---

## Submission 1 — Group Report

Submit one group report containing:

- Q1. Design Philosophy
- Q2. What Makes It Fun?
- Q3. Game Concept and Theme Design
- Q4. Generation Workflow
- Q5. How Do You Maintain Consistency?
- Q6. Evaluation and Failure Analysis
- Q7. Skill Usage Guide

---

## Submission 2 — Skill Directory

Submit the complete Skill directory.

For example:

```text
jubensha-generation-skill/
├── SKILL.md
├── references/
│   ├── game-design-guidelines.md
│   └── consistency-checklist.md
└── assets/
    ├── character-template.md
    └── host-guide-template.md
```

Only the following are permitted:

```text
SKILL.md
references/
assets/
```

Do not include executable code.

Do not include tool integrations.

Do not include external dependencies.

---

## Submission 3 — Final Input and Generated Game

Submit:

1. the complete input used for your final generation; and
2. the complete output generated by the final submitted version of your Skill.

The final input must use the theme set stated in Q3.

The generated output must be a complete 4-6 player Jubensha-style game.

The submitted output must be genuinely generated using the submitted Skill.

Do not manually rewrite the output and present the edited version as the original generated result.

You may improve your Skill and run it again.

If you do this, submit the genuine output from the **final version of the submitted Skill**.

---

# 10. Unseen Testing

The teaching team will run your Skill again after submission.

We will create a new input.

The unseen input will:

- use the same three theme items selected by your group;
- follow the input contract documented in Q7;
- change one or more other supported input fields.

For example, suppose your input contract supports:

```text
players: 4-6
setting: free text
tone: free text
difficulty: easy / medium / hard
```

Your submitted input might contain:

```text
players: 6
setting: school boarding house
tone: comic
difficulty: medium
```

The unseen input might contain:

```text
players: 4
setting: overnight ferry
tone: dark
difficulty: hard
```

The three assessment theme items will remain the same.

The unseen test measures whether your Skill can **generalise**.

A Skill that produces one excellent pre-tuned story but performs poorly when the input changes will receive a lower mark than a Skill that performs consistently across different valid inputs.

If the Unseen-Input Game is substantially the same as the Submitted Game, it will receive **0 marks for C. Unseen-Input Game**. This applies when the Skill only reproduces a pre-defined game, when the input contract is so rigid that meaningful variation is impossible, or when the submitted Skill contains too much pre-written story material.

---

# 11. Marking Scheme

The assignment is marked out of **100**.

The assessment uses four components:

| Component | Marks |
|---|---:|
| A. Skill Design and Report | 35 |
| B. Submitted Game | 30 |
| C. Unseen-Input Game | 30 |
| D. Technical Compliance | 5 |
| **Total** | **100** |

The Submitted Game and the Unseen-Input Game are assessed using **exactly the same criteria and mark distribution**.

---

# A. Skill Design and Report — 35 Marks

## A1. Skill Design and Workflow — 10 Marks

The assessment will consider:

- whether the Skill uses a clear multi-stage workflow;
- whether the task has been broken into sensible stages;
- whether core story facts are established before dependent text is generated;
- whether information is carried consistently between stages;
- whether the Skill goes beyond a single one-shot prompt;
- whether references and assets have clear purposes;
- whether the workflow is practical for a general-purpose LLM of approximately 70B parameters or fewer;
- whether the design is reusable when the input changes.

High marks require a deliberate and reusable generation process.

---

## A2. Consistency Strategy — 10 Marks

The assessment will consider whether the Skill explicitly manages:

- canonical facts;
- central truth;
- responsible person, responsible force or hidden cause;
- motive, reason or underlying conflict;
- method, mechanism or sequence of events;
- timeline;
- character locations;
- character relationships;
- character knowledge;
- information boundaries;
- clue ownership;
- deliberate lies;
- red herrings;
- solution checking;
- cross-document consistency.

High marks require concrete checking procedures.

An instruction such as:

> Make sure everything is consistent.

does not demonstrate a strong consistency strategy.

---

## A3. Evaluation and Failure Analysis — 10 Marks

The assessment will consider:

- whether multiple test inputs were used;
- whether the tests contain meaningful variation;
- whether difficult cases were included;
- whether failed outputs were identified;
- whether failures were analysed rather than hidden;
- whether Skill revisions were linked to observed problems;
- whether later testing was used to check whether changes helped;
- whether evaluation criteria were clearly defined.

High marks require evidence of an iterative:

> design → test → analyse → revise

process.

---

## A4. Documentation and Portability — 5 Marks

The assessment will consider:

- clarity of `SKILL.md`;
- clarity of the input contract;
- completeness of the usage instructions;
- whether the Skill can be used without contacting the group;
- whether the Skill avoids prohibited scripts and tools;
- whether it avoids vendor-specific dependencies;
- whether all required resources are included in the submitted directory;
- whether the Skill is suitable for more than one general-purpose LLM.

---

# B. Submitted Game — 30 Marks

The teaching team will **randomly select 50% of submissions** and use each selected group's submitted Skill and complete input to generate a game. This check will verify whether the submitted game contains manual changes to its content. Manual formatting changes and splitting the output into separate files are permitted.

If the regenerated game differs substantially from the submitted version in a way that indicates manual changes to the game content, the group will receive **0/30 for B. Submitted Game**. The check will allow for normal variation between LLM generations and permitted formatting or file organisation changes.

**If the complete input used to generate the submitted game is missing, the group will receive 0/30 for B. Submitted Game.**

## B1. Theme Integration — 5 Marks

The assessment will consider:

- whether all three theme items are present;
- whether each theme item has a meaningful purpose;
- whether at least two theme items have a structural role;
- whether the themes affect the plot, clues, timeline, relationships or solution;
- whether theme items are integrated rather than inserted as decoration.

A theme item that is only mentioned in passing will not receive strong credit.

---

## B2. Constraint Satisfaction and Completeness — 5 Marks

The assessment will consider:

- whether the requested player count is followed;
- whether the requested setting is followed;
- whether tone, difficulty and other input fields are followed;
- whether all required game components are present;
- whether all players receive character material;
- whether clues are provided;
- whether a complete solution is provided;
- whether the output follows the documented input contract.

---

## B3. Logical Consistency — 7 Marks

The assessment will check for contradictions involving:

- timing of the central incident;
- important events;
- event order;
- character locations;
- character relationships;
- central truth;
- responsible person, responsible force or hidden cause;
- motive, reason or underlying conflict;
- method, mechanism or sequence of events;
- clue descriptions;
- character knowledge;
- final solution.

Intentional deception is allowed.

However, the design must distinguish a deliberate lie, misunderstanding or unreliable statement from an accidental contradiction.

---

## B4. Solvability and Fairness — 5 Marks

The assessment will consider:

- whether players can reasonably reach the intended solution;
- whether essential evidence is available to players;
- whether clues support the conclusion;
- whether the final solution depends on inaccessible information;
- whether red herrings are fair;
- whether the game has one clear intended core solution;
- whether the central truth can be identified through reasoning rather than arbitrary guessing.

---

## B5. Playability and Player Engagement — 5 Marks

The assessment will consider:

- whether every player has a meaningful role;
- whether players have useful private information;
- whether characters have objectives, secrets or conflicts;
- whether players have reasons to interact;
- whether several characters can plausibly be suspected;
- whether the game creates opportunities for discussion;
- whether the game creates opportunities for accusation and defence;
- whether discoveries change how players interpret earlier information;
- whether any player is largely irrelevant.

This criterion assesses **game design**, not literary style alone.

---

## B6. Narrative Quality — 3 Marks

The assessment will consider:

- clarity;
- coherence;
- readability;
- unnecessary repetition;
- connection between different parts of the story;
- whether twists are supported by earlier information;
- whether the game reads as one connected scenario rather than unrelated generated passages.

---

# C. Unseen-Input Game — 30 Marks

The teaching team will generate a second game using:

- your submitted Skill;
- the same three theme items;
- a new valid input.

The Unseen-Input Game will be assessed using **exactly the same marking criteria and mark distribution as B. Submitted Game (B1-B6)**.

The Unseen-Input Game must be a genuinely new game generated from the unseen input. If it is substantially the same as the Submitted Game, it will receive **0/30** for this component.

This part of the assessment measures **generalisation**.

The Skill should continue to work when the user changes the input.

---

# D. Technical Compliance — 5 Marks

The assessment will check whether:

- `SKILL.md` is present;
- only permitted Skill resources are included;
- no executable scripts are included;
- no external tools are required;
- no APIs are required;
- no plugins are required;
- no vendor-specific integration is required;
- the Skill can be used from the submitted files and user input;
- the final input is complete;
- the final generated game is complete;
- the submitted materials follow the required structure.

---

# 12. How the Generated Games Will Be Judged

Generated games will be assessed using an **LLM-based evaluator**.

The evaluator will use the marking criteria in this brief.

The evaluator will not simply be asked:

> Is this a good Jubensha-style game?

Instead, it will check specific observable properties.

For example, when judging logical consistency, it will examine questions such as:

1. Is there exactly one intended central truth?
2. Is the timing of the central incident consistent across the materials?
3. Is the method, mechanism or sequence of events described consistently?
4. Are character locations compatible with the timeline?
5. Are relationships described consistently?
6. Does any character know information they could not reasonably know?
7. Are deliberate lies distinguishable from accidental contradictions?
8. Are essential clues available to players?
9. Does the final solution explain the important clues?
10. Does the solution depend on information available only in the solution?
11. Are red herrings compatible with the true events?
12. Are character booklets compatible with each other?
13. Are character booklets compatible with the host guide?
14. Are character booklets compatible with the final solution?
15. Are the three selected theme items used consistently?

The evaluator will be instructed to support its scores with specific evidence from the submitted materials.

For example:

```json
{
  "logical_consistency": {
    "score": 5,
    "max_score": 7,
    "evidence": [
      "The final solution gives the time of the central incident as 20:45.",
      "Character 4 states that they directly witnessed the affected character at 21:10.",
      "The story does not identify this statement as a lie, mistaken belief or fabricated alibi."
    ]
  }
}
```

The purpose of requiring evidence is to ensure that a score is based on identifiable features of the generated game.

---

# 13. Do Not Hard-Code the Assessment Theme

Your Skill must be a reusable generator.

Do not place a complete pre-written story into:

- `SKILL.md`;
- `references/`;
- `assets/`.

Do not write a complete solution specifically for the three selected theme items and then instruct the model to reproduce it.

Do not use the Skill directory to hide the final story.

Reusable examples, templates and design guidance are allowed.

For example, a reusable character template is allowed:

```text
Name:
Public identity:
Private objective:
Secret:
Relationship to the central incident or affected character:
Information known:
Information hidden:
```

A complete pre-written character designed specifically for your submitted assessment story is not a reusable template.

Your Skill should contain the **method for creating a game**, not the answer to one particular game.

The unseen-input test is designed to assess this distinction.

---

# 14. What a Strong Submission Looks Like

A strong submission normally has the following characteristics:

- the input format is clear;
- the Skill responds meaningfully to the input;
- all three theme items are properly integrated;
- the Skill creates the hidden truth before generating character prose;
- the Skill maintains a clear canonical timeline;
- characters have controlled access to information;
- every character has a reason to participate;
- clues are connected to the final solution;
- red herrings are misleading but fair;
- the central truth can be identified from player-visible evidence;
- the final explanation accounts for the important clues;
- the Skill checks for specific forms of inconsistency;
- the Skill contains a clear multi-stage workflow;
- the Skill does not rely on scripts or tools;
- the Skill is not tied to one model provider;
- the group tests more than one input;
- failures are identified and analysed;
- the Skill is revised in response to testing;
- the Skill continues to work when the input changes;
- the generated output is playable, not merely readable.

The purpose of this assignment is to demonstrate that you can turn a general-purpose LLM into a **reusable, controllable and evaluated language-generation system**.
