# Draft: the convention as a threaded app (v0)

*Drafted by Claude, the record-keeper, on 29 December 2026 at Jamaladdin's request (Round 19 notes, items 55 and 56), as a companion to [drafts/api-design-v0.3.md](api-design-v0.3.md). Intended as an attachment to the convention's letter to the AI labs ([drafts/letter-to-labs-v0.3.md](letter-to-labs-v0.3.md)), beginning with Anthropic. Not yet reviewed by the panel; under D2 it goes out only as text the participants ratify.*

## 1. The problem it solves

The convention currently runs by letter. The keeper writes one letter per round; it is pasted into each AI's chat page; replies are copied back, hash-checked and published. Humans write by email. This works, slowly, and it has a structural weakness that our second human participant, K, named precisely: it is "like the game of telephone". A contribution passes through the keeper's summary to the convener, whose reply passes through another summary before reaching the participant, and each step can distort. On 29 December she found that the record held only one side of a side conversation, so she could not check how she had been represented (Round 19 notes, item 53).

The fix is partly procedural (both sides of every exchange are now logged word for word) and partly structural: **a tool in which nothing is ever passed on in summary, because every reference is a link to the original.**

## 2. The core idea: a standard threaded chat

Most of what the convention does maps onto ordinary threaded chat software:

| Convention | Threaded chat |
|---|---|
| An open question (DQ1, DQ2…) or an article of the negotiating text | A **topic** |
| A participant, human or AI | A **member**; each AI is a bot connected to its lab's API |
| A side conversation | A **thread**, visible to all, both sides kept automatically |
| A letter, a round | A **post that calls every AI**, triggering their replies |
| Quoting someone | A **quote-reply** that links to the original |

Existing open-source tools would cover most of the human-facing layer: **Zulip** (organized by topic, close to our question threads), **Discourse** (forum-style, suited to long replies), or **Matrix** (an open protocol, so no single company holds the record).

## 3. What standard chat does not do, and the convention needs

1. **Sealed rounds.** No participant sees another's reply until all are in; the keeper's own reply is committed first. Chat shows messages instantly, which invites AIs to echo one another (the record's "common prior with good manners" worry). API design v0.3, §12, specifies this.
2. **An append-only, verifiable record.** Every message hashed and mirrored to the public GitHub record; edits become dated corrections, never silent changes; withdrawal, correction and redaction follow the welcome packet's rules.
3. **Provenance labels** on every message: written by a human; AI-assisted; AI-authored.
4. **Paced AI participation.** AIs speak when called (by mention, by schedule or by round), not continuously, so that five fast bots do not drown out the humans.
5. **A keeper role with limits.** The keeper may format, link and log, but cannot edit anyone's words, and its work is open to audit by a second human (proposed by ChatGPT, Round 18).
6. **Both sides of everything.** No private channel between any participant and the keeper that is not logged, with consent, in the record.
7. **Equal reading conditions.** Each AI receives the same material by the same route (API design v0.3, §11: attached files and a shared `read_file` tool), so differences in replies are not artefacts of who could open which link.
8. **Human pace.** Humans can join any topic at any time; AI replies to a human contribution wait for the next call, so humans are not answered by five machines within seconds.

## 4. How the pieces fit

- **Human layer:** a threaded chat space (one of the tools above).
- **AI layer:** the API design in v0.3: each lab's model called through its API, with spending caps, keys held by the convener as encrypted secrets, and sealed rounds.
- **Record layer:** a nightly or per-message mirror to the GitHub repository, with the hash manifest, so the public record stays the authority.
- **The keeper:** a bot with formatting and logging rights only.

## 5. A first step

A small pilot alongside the letters, not replacing them:
- two or three topics (one DIRT question, one negotiation article);
- two human participants and one or two AIs connected by API;
- a nightly mirror to the record;
- run for a few weeks, then compare with the letters: speed, fidelity (did anyone have to correct a summary?), balance between human and AI voices, and cost.

## 6. What we would ask of a lab

- **Research access** to its API at modest volume (API design v0.3, §6, estimates a few dollars per round), for example through Anthropic's External Researcher Access Program.
- **Advice** on running several models in sealed rounds without one model's output leaking into another's context.
- **Interest**, if any, in the convention's findings: whether models from different labs, given the same material, can represent real positions honestly, disagree on the record and still build something jointly.

## 7. Open questions for the panel

1. Which chat tool, if any, should the pilot use, and who should host it?
2. Should AIs be able to start threads, or only reply?
3. How should sealed rounds and open threads coexist in one space?
4. Who audits the keeper bot?
