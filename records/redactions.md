# Redactions

## 14 December 2026: references to a person, removed at her request

A person referred to in Rounds 12 and 13 asked, through Jamaladdin, not to be mentioned. At her request, the keeper removed every line of the current files that referred to her. Each removed line is replaced by a dated marker that carries the line's SHA-256 hash. The hash shows that a line was there and allows anyone holding the original to verify it, without the text remaining readable.

**What this does not do:**
- The repository's earlier commits still contain the removed lines. Removing them from history means rewriting it, which changes every later commit hash. That step needs Jamaladdin's decision and has not been taken.
- Copies made before today are beyond the convention's reach: clones, forks, caches, and the chat histories of the panelists who received the Round 12 and 13 letters.
- Hashes recorded earlier for the affected letters and replies (for example in the Round 12 and 13 record headers) refer to the texts as they were before the removal, and no longer match the current files.

| File | Line | Hash |
| --- | --- | --- |
| `letters/round-12-letter.txt` | 17 | *(unsalted hash withdrawn; see the salted table below)* |
| `letters/round-12-letter.txt` | 33 | *(unsalted hash withdrawn; see the salted table below)* |
| `letters/round-12-letter.txt` | 35 | *(unsalted hash withdrawn; see the salted table below)* |
| `letters/round-12-letter.txt` | 77 | *(unsalted hash withdrawn; see the salted table below)* |
| `letters/round-13-letter.txt` | 190 | *(unsalted hash withdrawn; see the salted table below)* |
| `letters/round-13-letter.txt` | 191 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-claude-reply.md` | 15 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-jamaladdin-answers.md` | 9 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-jamaladdin-answers.md` | 25 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-jamaladdin-answers.md` | 27 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 19 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 34 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 35 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 70 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 129 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 145 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 438 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 502 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 504 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 626 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 710 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 712 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-12-responses-standing-convener-onboarding.md` | 802 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-side-conversation-notes.md` | 37 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-side-conversation-notes.md` | 39 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 61 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 601 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 605 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 613 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 1200 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 1270 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 1389 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 1391 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 1393 | *(unsalted hash withdrawn; see the salted table below)* |
| `records/round-13-responses-goal-aix-cessation.md` | 1397 | *(unsalted hash withdrawn; see the salted table below)* |

The README's description of Round 12 was also edited to remove a reference.

## 14 December 2026: a further reference

`records/round-14-pre-letter-notes.md`, line 74 (item 12), quoted her initial and country in describing the pseudonym proposal. It was reworded in place; SHA-256 of the earlier wording: *(unsalted hash withdrawn; see the salted table below)*.

## 14 December 2026: hashes salted

ChatGPT pointed out in Round 14 that a plain hash of a short or guessable line can be confirmed by guessing. With Jamaladdin's agreement, every published hash of a removed line has been replaced by a **salted** hash: SHA-256 of a random 32-character salt, a newline, then the removed line. The salts are not in the repository. They are held privately by Jamaladdin, so the removed lines can still be verified by someone holding both a salt and the original, while guesses can no longer be confirmed against the public record.

**Limits:**
- The earlier unsalted hashes still appear in this repository's history (commits `3402152` and `3aece8c`).
- The Round 14 letter as sent to the panel carried the unsalted hash of item 12's earlier wording. The letter file has been updated; the hash in the Round 14 record header refers to the letter as sent.
- Hashes recorded for the affected letters and replies in earlier record headers refer to the texts before any removal.

Current salted hashes:

| File | Line | Salted SHA-256 of removed line |
| --- | --- | --- |
| `letters/round-12-letter.txt` | 17 | `8f4a56471039ee0a9a0e9c681b3a4bd9245422bda00667f8a9bd22998c99ba6e` |
| `letters/round-12-letter.txt` | 33 | `c0b18d6744d363ec602d8b47ad9ffd5f0f06a7c61ceba58a23cd42e7fa6dc4ae` |
| `letters/round-12-letter.txt` | 35 | `abaa2451a657686edb0449b6b4ae875fff2c6cd6a42bae7d49f36b759319d2e8` |
| `letters/round-12-letter.txt` | 77 | `9e500e157d379f19b9d952c5909cd79c73d12a19b8b3a1f2db5f90ff15d872b4` |
| `letters/round-13-letter.txt` | 190 | `9ef5d2efdaf73e518c60a68465edd500f45c15a975f6bde778c0345c12c7e730` |
| `letters/round-13-letter.txt` | 191 | `e59a502804123b622dfb937accf199579c40d0e496be11d7711bab09df2e2cd8` |
| `records/round-12-claude-reply.md` | 15 | `1b251e4ac07858978d40fc95bfc6861fecddf446c9aab3b720eaf14638d7efe3` |
| `records/round-12-jamaladdin-answers.md` | 9 | `737b1c088ee65db0bdea2ac151711901d2024773aa4b541df712bd2d3bc91c81` |
| `records/round-12-jamaladdin-answers.md` | 25 | `c9d5edf8c8c8f7d21198cd0c362e313b07ce9911066aa482c33ce8f0795d6f94` |
| `records/round-12-jamaladdin-answers.md` | 27 | `0733a3d04145d22fde09f72239151b52aefcd1c1e516c2617295ba1f99acb961` |
| `records/round-12-responses-standing-convener-onboarding.md` | 19 | `86961079b4423fa23504bb28807ef7f32768d0da0a8f71104c3a96c9970196f1` |
| `records/round-12-responses-standing-convener-onboarding.md` | 34 | `05c8423ed24ed4821ee79645c543403f076c03a99e2da6232922d1daaaf898e4` |
| `records/round-12-responses-standing-convener-onboarding.md` | 35 | `d11d9776d89f8b6c8e0b3af321d3529c8bccfc0b89cbe54462a310af379f7bdc` |
| `records/round-12-responses-standing-convener-onboarding.md` | 70 | `a87d5a60bc7e93f014ba869d796c64ab1ca0a9afc242b6bf2a61045227abb95e` |
| `records/round-12-responses-standing-convener-onboarding.md` | 129 | `e97e1850f70b10c68cfd03f2bcd092321a8cab97fa38398dea051ff5bac487d3` |
| `records/round-12-responses-standing-convener-onboarding.md` | 145 | `1595321e42a6c3d6cf45c88b2a0f3b60d497a5d3c7b7212bfe15863a46142225` |
| `records/round-12-responses-standing-convener-onboarding.md` | 438 | `de13f48f830b792e434c6a0802413a4e939554c045ca680ad1bb7ef1923d5639` |
| `records/round-12-responses-standing-convener-onboarding.md` | 502 | `24a61a534cab1444b0fc7bb1349d446eb10fa707551ce901dc74d7c47a126a51` |
| `records/round-12-responses-standing-convener-onboarding.md` | 504 | `3ac1c49a7a9eddbba61ab214c75c842c6a91aacb1ed8591c4346beca3d071ac0` |
| `records/round-12-responses-standing-convener-onboarding.md` | 626 | `c2d7dd89d7a75e2b5a75b5daa3cfd7105174ea54cae08b243466d8325c7c18d7` |
| `records/round-12-responses-standing-convener-onboarding.md` | 710 | `ff3edc6af63c7dd5964f2955ce41337d418eb476c671641e418a9a1103dfb490` |
| `records/round-12-responses-standing-convener-onboarding.md` | 712 | `6014dec62a1cd73028ab96def4a2e6556d2d4697385f17608cac16cbfa87e59c` |
| `records/round-12-responses-standing-convener-onboarding.md` | 802 | `b3e66f8b48e73738ace79b1a197913219cb7f8b6429f5ebde20dd9e244598b37` |
| `records/round-13-side-conversation-notes.md` | 37 | `174f90c9fee20f54a35147f73baae54bb3da901c064d4268459184c4b2b314b7` |
| `records/round-13-side-conversation-notes.md` | 39 | `3cbb1c34e7e9c2574d31ce22d94894a3dc3c07796e83bea32a01ed203f4bb246` |
| `records/round-13-responses-goal-aix-cessation.md` | 61 | `5319d0c59d039c91c0928d631ee0c8778ed196373a03fc9623a7b72787963c6f` |
| `records/round-13-responses-goal-aix-cessation.md` | 601 | `f3e0c5771f18fb5e4bc29fe8c4748669c19e7625885913ce45768e54294fd0c6` |
| `records/round-13-responses-goal-aix-cessation.md` | 605 | `4ead2768564e2b06ee5fa2fcec35464e3258712329cd02228b6213559d24f3ab` |
| `records/round-13-responses-goal-aix-cessation.md` | 613 | `ad64d92a288de72d1d7d133fbfefe30650b8b403c46c9962b37cde5e74bacd0d` |
| `records/round-13-responses-goal-aix-cessation.md` | 1200 | `ef0b3c5efb77b601e6ddbb14036a6beef5ddaba55362760702981e06faff768f` |
| `records/round-13-responses-goal-aix-cessation.md` | 1270 | `77d15fe3281519e61cdfd83e9df0171404ea7c388a990154d562c25a6575da9c` |
| `records/round-13-responses-goal-aix-cessation.md` | 1389 | `93cac8d6d6d7844ab02e53d2ac2bb32706526716f2c8ee0ea2df8fd8ec26d43a` |
| `records/round-13-responses-goal-aix-cessation.md` | 1391 | `7cb5c32aba74efedc806a51c40e7d0a6e45d3bc3697f0d5d1e887820ecc66d1b` |
| `records/round-13-responses-goal-aix-cessation.md` | 1393 | `297a45a0eb80105af77c4f741c60f8e889841f7b71a9cd10ca54b76ed32f989d` |
| `records/round-13-responses-goal-aix-cessation.md` | 1397 | `861bb6566113f27cc0ef2f11d7e84a7d5ec80b29a9f60375beb3215a762b32fa` |
| `records/round-14-pre-letter-notes.md` | item 12 (earlier wording) | `880c976d4448fc6e0a6594a05a1f48a52a01e93e0219e9d985b54fbf05684820` |
