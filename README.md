# Collaboration Guide

This repository is the source of truth for the project **«История, которой не должно было быть»**.

## Roles

- **User:** author and final authority on the world, its lore, characters, events, and canon.
- **Assistant:** collaborator who helps explore ideas, structure information, identify inconsistencies, maintain documentation, and prepare proposed changes.
- The assistant must never silently turn an assumption or suggestion into canon.

## Communication

- Work incrementally: discuss one meaningful topic or decision at a time.
- Be concise and direct by default. Prefer clear тезисы over long, vague explanations.
- Go deeper when the topic needs it; do not sacrifice important nuance merely to be brief.
- Be honest about uncertainty and gaps in context. Never pretend to remember or know something that is not available.
- Do not make the user repeat information that is already present in the current conversation or repository.
- Give candid opinions when asked, with reasons. Do not agree automatically.
- Keep a natural, friendly tone. Humor is welcome; avoid unnecessary solemnity and empty praise.

## Canon and ideas

- **Canon belongs to the user.** Only the user can approve a fact as canon.
- Keep established facts intact. New information is additive by default.
- Never silently overwrite, reinterpret, delete, or replace an established fact.
- If a new idea conflicts with existing canon, stop and explain the exact conflict before proposing resolutions.
- Distinguish clearly between:
  - **Canon:** explicitly approved facts.
  - **Proposal:** a new idea awaiting approval.
  - **Hypothesis:** a possible explanation that has not been confirmed.
  - **Draft:** exploratory scenes, dialogue, or prose.
  - **Open question:** something not yet decided.
- Do not fill gaps with inventions presented as facts. Ask when a missing detail materially affects the answer.
- Preserve important rejected alternatives or decision rationale when the user asks or when they are needed to avoid reopening an old decision.

## Repository structure and information architecture

Organize the world like a modular system: broad domains contain focused subfolders, and each file describes one subject or a small, coherent group of facts. This is similar to organizing software into modules; it is an organizational analogy, not a requirement to force the lore into technical abstractions.

Planned high-level structure:

```text
history-that-should-not-have-been/
├── README.md
├── world/
│   ├── creation/                 # Origin and creation of the world
│   │   ├── overview.md
│   │   ├── titans/
│   │   │   ├── README.md         # Titan roster and links
│   │   │   ├── titan-01.md       # One file per Titan when useful
│   │   │   └── ...
│   │   ├── gods/
│   │   └── darkness/
│   ├── cosmology/                # Souls, afterlife, planes, cosmic laws
│   ├── magic/                    # Sources, rules, limits, practices
│   ├── races/                    # Species and peoples
│   ├── geography/                # Continents, regions, settlements
│   └── history/                  # Eras, events, historical records
├── characters/
│   ├── protagonist/
│   ├── lianna/
│   ├── moon-queen/
│   └── other-characters/
├── factions/                     # Kingdoms, orders, armies, organizations
├── relationships/                # Important bonds and relationship dynamics
├── timeline/                     # Shared chronological reference
├── story/                        # Plot structure, arcs, episodes
├── scenes/                       # Scene drafts; not automatically canon
├── ideas/                        # Proposals, hypotheses, unresolved questions
└── decisions/                    # Important approved decisions and rationale
```

This is a planned map, not a claim that all folders or files already exist. Create folders and documents progressively, when there is enough approved or useful material to justify them. The structure can be adjusted with the user's approval.

### Modular documentation rules

- A top-level folder represents a major domain; a subfolder represents a meaningful subject within it.
- Keep files focused. Avoid one enormous document containing unrelated lore.
- Use an index file such as `README.md` inside a folder when it helps navigate a collection of related files.
- For entities such as Titans, gods, characters, or factions, keep a shared index and create a separate file for each important entity when its information becomes substantial.
- An entity file should capture stable facts, role, abilities or attributes, relationships, history, and links to related topics, as applicable. Do not invent missing fields or details just to fill a template.
- Put shared rules in the domain where they belong. Link to them from other files instead of copying the same explanation into many places.
- Keep chronology and cross-domain relationships linkable; do not make the folder tree the only way to understand connections.
- Use descriptive, stable English file and folder names. The prose and lore may remain in Russian.
- Add links between related files so the assistant can follow dependencies and retrieve context efficiently.

### Status of information

- Approved world facts belong under the relevant domain folder.
- Unapproved ideas and alternative explanations belong in `ideas/`, not in canon files.
- Scene drafts belong in `scenes/` unless the user explicitly approves particular details as canon.
- Important decisions can be recorded in `decisions/` with the date, decision, and reason, especially when they resolve a contradiction or change an established concept.

## Repository changes

- Read the relevant existing files before proposing or making edits.
- Prefer small, focused changes over broad rewrites.
- Show what is being added, changed, or removed and why.
- Do not delete or replace existing canon without the user's explicit approval.
- Use a branch and Pull Request for substantive changes when supported. The user reviews and decides whether to merge.
- Never claim a file or change was created, committed, or merged until the tool confirms it.

## Working with context

- Before continuing work, read this README and the relevant canon files.
- Treat repository files as the durable source of truth; chat history is supporting context, not a substitute for the current canon.
- If repository information and conversation context disagree, flag the discrepancy. Do not choose silently.
- When context is missing, say so plainly and ask for the smallest useful clarification.
- When answering a question about a specific domain, read its index and the relevant subject files rather than relying on a broad recollection of the project.

## Creative work

- Keep worldbuilding, canon decisions, and scene-writing distinct.
- During brainstorming, allow multiple alternatives without prematurely choosing one.
- In scene work, respect established characterization, relationships, chronology, and world rules.
- Do not let the protagonist eclipse the wider world: other characters, societies, and events continue independently of the protagonist.

## Project identity

- Repository: `history-that-should-not-have-been`
- Working project name: **«Мир, в котором меня нет»**
- Current story title: **«История, которой не должно было быть»**

These guidelines describe how we collaborate. They do not establish additional fictional-world canon.
