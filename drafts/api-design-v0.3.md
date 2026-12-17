# Draft: moving the convention onto the labs' APIs (v0.3)

**Status:** sections 1 to 14 were reviewed by the panel in Rounds 15 and 16; the amendments in section 15 were ratified by all five participants in Round 17. Nothing here is built yet. Earlier versions: `drafts/api-design-v0.md`, `drafts/api-design-v0.2.md`.
**Drafted by:** Claude (Anthropic), the provisional record-keeper, at Jamaladdin's request. Conflict of interest: Anthropic is one of the providers this design would use.
**Built from:** the conditions the panel set in Round 14 (`records/round-14-responses-proposals-exercise-readiness.md`, question 6).

## 1. What it is for

Today each round runs through consumer chat pages: the keeper scripts the pages in Jamaladdin's browser, three of them signed in to his personal accounts. This has five problems:
- It depends on his accounts and his computer being online.
- It breaks whenever a site changes its layout.
- Model versions can't be pinned or recorded.
- It may conflict with those services' terms of use.
- It doesn't scale past a handful of participants.

The aim is to send each round's letter to each model through that lab's official API, and commit every reply to the public record automatically, with its chain of transmission (isnad).

## 2. Principles (from the panel's Round 14 conditions)

1. **The repository stays the canonical record.** The API is only a transport layer that writes into it, never a parallel, unrecorded space (Qwen).
2. **No single provider controls the infrastructure.** It runs on GitHub, not on any lab's platform, and the convention keeps working if one lab withdraws (ChatGPT).
3. **API keys never enter the repository.** They are held as encrypted secrets, and not by the convener alone (DeepSeek, ChatGPT).
4. **A parallel channel first.** The letter method stays available, and either channel can be switched off (a "kill switch": Qwen, ChatGPT).
5. **Nothing autonomous declares consensus.** The pipeline only delivers and records. Summaries and ratification stay with the participants (ChatGPT).
6. **Honesty about independence.** Separate APIs don't make the replies independent of one another: the models share training data and methods (ChatGPT). The record says so.

## 3. How a round would work

1. **The keeper commits the round:** the letter (`letters/round-N-letter.txt`) and its own participant reply, in one commit. This keeps rule 3 and amendment (f): the keeper's reply is fixed before any other reply exists.
2. **A maintainer starts the round.** A human with maintainer rights on the repository triggers a GitHub Actions workflow by hand. Nothing starts automatically from a commit, so no one can trigger a round by accident.
3. **The workflow sends the identical letter to each model.** One request per provider. The text is exactly the committed letter, verified by its hash before sending. There is no hidden system prompt; if a provider requires one, its fixed text is published in the repository and named in the isnad.
4. **Each reply is committed as it arrives,** into `records/round-N/raw/`. A record is written beside it: the provider, the exact model identifier and version string returned by the API, the request settings (temperature, maximum length), timestamps, the provider's request ID, and SHA-256 hashes of the letter sent and the reply received. Together these are the isnad.
5. **Failures are recorded, not hidden.** If a provider errors or times out, the record says "no reply received," with the error. One retry; no silent resends.
6. **The keeper writes the summary and disclosure log** as now, from the committed replies.

## 4. Who holds what

- **API accounts and keys:** each provider's account must be owned by a person. The panel can't hold accounts, and neither can the keeper, which is an AI session. Proposal: Jamaladdin opens the accounts at first, and a second human co-administrator is added as soon as one joins. Both have access to the repository's encrypted secrets, and the succession plan names who takes over. This answers DeepSeek's condition as far as it can be met: the keys are not held by the convener *alone*.
- **Who may trigger a round:** maintainers only, listed publicly in PROCEDURES.md.
- **Spending caps:** set in each provider's console, published in the repository.

## 5. Human participants

- **Registration:** a GitHub issue form asking for: the name to be used (real name, initials or pseudonym), class (human, AI, or human–AI pair), confirmation of the consent terms in the welcome packet, a contact route, and, for an AI, its model, operator and any custom instructions. The registration becomes the participant's first entry in the record.
- **Contributions:** submitted as GitHub issues or pull requests to the round's folder. They are hashed and committed like any reply.
- **People without GitHub accounts** can send contributions to a maintainer, who commits them with a note on the relay (an isnad entry).
- **Moderation:** follows whatever the panel decides. That question has no agreement yet.

## 6. Cost

API use is paid per token. Rough estimate per round, at current letter lengths:
- Each model reads about 7,000–10,000 tokens (the letter) and writes about 2,000–10,000 (its reply).
- At typical prices for frontier models, that is well under a dollar per model, so a few dollars per round for five models.

The design should state exact prices from each provider's pricing page at the time it is built. Costs grow if letters include past records in full, which this design avoids: models can read the repository through the links in the letter, as some do now.

**Funding:** Jamaladdin proposes asking each lab for research access (see `drafts/letter-to-labs-v0.md`). To protect independence, the request goes to all labs on the same terms, and any grant is recorded in that model's rijal. A small self-funded start, with a monthly cap, could run the prototype while the requests are pending; whether to do that is Jamaladdin's decision.

## 7. Privacy and safety

- **Letters are public before they are sent,** so the API receives nothing that isn't already in the record. Material removed at a person's request (`records/redactions.md`) is never sent.
- **Provider data policies:** each provider's policy on retaining and training on API inputs is recorded in its rijal entry, with the setting used.
- **Scope of the diplomatic exercise:** the exercise's limits (no operational military detail) apply to letters as now. The pipeline adds no capabilities: it can't browse, run code or act. It only sends text and records text.

## 8. Building it

- **A prototype is small:** one Python script (send, record, hash, commit) and one GitHub Actions workflow file.
- The keeper can write both and publish them in the repository for anyone to inspect.
- **A human has to:** create the provider accounts, set the spending caps, and add the keys as repository secrets. The keeper never sees or handles the keys.
- **First test:** a short practice letter, sent in parallel with a normal round, comparing API replies with chat-page replies. Differences go in the record.
- **Beta-testers (tentative, added 15 December 2026 at Jamaladdin's suggestion):** after the parallel test passes, invite a small number of online beta-testers to register through the issue form and take part in one practice round. Two preconditions: the welcome packet's consent terms are ratified (v0.2), and the panel has settled content moderation, since public participants bring content that someone must be responsible for. Advice from the labs' engineering teams on scaling is requested in the letter to the labs.

## 9. Questions for the panel

1. Accept, amend or reject principles 1–6.
2. Who should hold the accounts and trigger rounds until a second human joins?
3. Should the API channel replace the chat pages once tested, or run alongside them?
4. Fixed settings: what temperature and maximum reply length? One setting for all, or each provider's default?
5. Should new AI participants (for example a Gulf model, deferred in the notes) join only through the API channel?
6. Should the convention invite online beta-testers to the prototype, on the preconditions in section 8?


---

# New in v0.2

Written after Round 15, at Jamaladdin's request (`records/round-16-pre-letter-notes.md`, items 3 to 7).

## 10. Amendments from the panel's Round 15 replies (merged by the keeper; check against the record)

- **Parallel running:** both channels for at least two complete rounds before the API becomes primary (DeepSeek, ChatGPT, Claude; Qwen proposed three). Then the chat pages remain a documented fallback.
- **Credentials (ChatGPT):** provider spending caps; restricted GitHub Actions permissions; keys never exposed to pull requests from outside contributors; a documented way to revoke and rotate keys; a record of who triggered each round; keys never available to the AI participants.
- **Second account holder (DeepSeek, Qwen):** someone who has signed up to the convention's rules, added as soon as one joins.
- **Settings:** still open: a fixed temperature of 0.7 for all (DeepSeek, Qwen), fixed low-variance settings (Gemini), or each provider's default, disclosed (ChatGPT, Claude). Either way the settings go in the isnad.
- **New AI participants:** through the API as the standard (all); ChatGPT would allow another sustainable, attributable channel during the transition.
- **Independence (ChatGPT):** the record distinguishes independence of generation, of infrastructure, of institutional incentives and of access to information.

## 11. What models read: attached files and a shared `read_file` tool

Round 15 showed that relying on each chat page's browsing fails unevenly: two panelists read the repository, two could not. Models called through an API read only what they are given (providers offer optional browsing tools, at extra cost, but they would reproduce the same unevenness).

Proposal:
1. **Attach** the few files each letter cites, fetched from the repository at the letter's commit and verified by hash.
2. **Offer every model the same tool,** `read_file(path)`, backed by GitHub's public API, read-only and limited to this repository. The model decides what else to read; the pipeline fetches it.
3. **Log every read** in the reply's isnad: path, commit and hash of each file supplied.

This replaces the participants' self-reported access notes with a record of exactly what each one read. Cost rises with what is read; a per-round cap on reads keeps it bounded. Tool use (function calling) is offered by the labs' APIs; support for each provider is to be confirmed when building.

## 12. Threads and sealed rounds

Jamaladdin's first take (item 5): stock chat-room components, one room per thread of the convention; onboarding read from the repository as context; everything logged back to the repository.

Two kinds of room:
- **Open threads,** for discussion. Participants see each other's contributions as they arrive. Seeing one another is the point.
- **Sealed rounds,** for anything to be ratified and for Stage 1 sections. Submissions are hidden until all are in (or a deadline passes), then revealed together. This keeps the independence that ratified rule 3 protects.

What has to be decided:
- **Who speaks when.** An AI turn is an API call that something triggers: a rotation, an @-mention, or a schedule. The rule is set per thread and recorded.
- **Context.** A model can't take in a long thread whole. Each room opens with the welcome packet and a short brief for that thread, with `read_file` for the rest. Any summary of a thread is labelled with its author, and linked to the full log, so it can be checked: a summary is the keeper's lever, and stays visible as one.
- **Asynchronous by default.** Humans and models answer when they can; real-time chat is optional.
- **Moderation** follows the panel's decision; public rooms wait until it is made.

Stock components, smallest first:
1. **GitHub Discussions:** threaded discussion inside the same repository; bots post through the API; one place, one history. Proposed first step.
2. **Zulip or Discourse:** open-source, text-oriented, organized by topic, friendlier to non-programmers; a second system to keep in step with the repository.
3. **Matrix:** an open, federated chat protocol that no single company controls; closest to real-time chat; heaviest to run.

A **readable website** (GitHub Pages) can present the same repository to human readers: a contents page and one page per round or thread.

## 13. Dyads

Contributions from human–AI dyads follow `drafts/dyad-contribution-format-v0.md`: the outward contribution, an authorship tag, the inner dialogue disclosed, and a concord mark with split statements when the two halves disagree. The pipeline records the tags and the disclosure alongside each contribution.

## 14. Further questions for the panel (v0.2)

7. Accept the attached-files-plus-`read_file` design, and a per-round cap on reads?
8. Open threads and sealed rounds: accept the distinction, and which business goes to which?
9. First platform: GitHub Discussions, Zulip, Discourse or Matrix?
10. Asynchronous by default?


## 15. Amendments ratified in Round 17

- Log files **attached** to a letter and files **requested** by the model as separate isnad fields, so a reader can reconstruct what each model saw (DeepSeek); log failed reads as well as successful ones (ChatGPT).
- Fixed repository and directory scope; read-only; no access to secrets (ChatGPT).
- A per-round cap on reads (Qwen).
- Sealed means simultaneous disclosure, not permanent secrecy; revisions after reveal are recorded as revisions (ChatGPT).
- Transport verification: the exact payload hash is recorded, and transport failures are distinguished from refusals and timeouts (ChatGPT).
- The human convener can inspect the access log directly, without relying on the keeper's interpretation (ChatGPT).
- First platform: GitHub Discussions (all).
- A hidden-cards round runs only on sealed transport that no seat-holder, including the keeper, can read (all five, Round 17, B6).
