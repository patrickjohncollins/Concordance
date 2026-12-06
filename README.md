# Concordance

*Concordance* (from the Latin for "hearts together") is a way for people to look after each other: sharing what we have, governing fairly what is scarce, and deciding together, in small circles anyone may join and anyone may leave.

It begins with a pledge, the first line of the Charter: *we pledge to treat ourselves, each other and the world with love, kindness and respect.*

## Why it exists

We became human by caring for each other, and we can stay human the same way. That care is still everywhere, in a pantry on a street corner, a work day in a valley, a neighbor's knock on a hot afternoon. But it is scattered and fragile, and more of what we need is bought rather than given.

Concordance is an attempt to gather it again: not by going back, and not by waiting for someone in charge, but by people in small circles choosing to look after each other, joining with other circles, and passing it on. The longer telling is in [The Story of Concordance](stories/the-story-of-concordance.md), and [Who Knocks](stories/who-knocks.md) shows what it might feel like in one person's life.

## What it is

Concordance has three parts:

- **The Charter**, the root accord every circle shares: seven principles, how we live, how we decide, and what we do when things go wrong. Read it in [`accords/charter/words/en.md`](accords/charter/words/en.md).
- **Accords**, agreements for particular purposes that grow from the Charter, such as Mutual Aid, Gifting and Work Day. A circle adopts the Charter first, then the accords that fit it. See [`accords/`](accords/).
- **The tool**, an open, local-first, peer-to-peer app and the small home servers ("hearths") that carry it. Each member holds their own keys, every record is signed, and there is no central server. Anyone can take part without it. It is specified in draft RFCs in [`rfc/`](rfc/), starting with the [overview](rfc/drafts/overview.md).

In its own language, Selewa, Concordance is called *Selewa*. The language's seed is in [`accords/selewa/`](accords/selewa/).

## What's new here

Almost nothing in Concordance is new on its own. Its ideas come from many traditions of sharing, deciding and repair (see [`SOURCES.md`](SOURCES.md)), and its tool stands on local-first and peer-to-peer work by others. What is new is how they are joined:

- **Promises, not commands.** Every rule in an accord has a kind: a promise, a freedom, a request, a hope or a protection. The app reminds people of promises but never enforces them; only protections can stop anyone, and each one says who it protects. Most software that holds a group's rules enforces them. Concordance holds the rules and enforces only what keeps people safe. See "Provision kinds" in the [accord format](rfc/drafts/accord-format.md).
- **Nothing to keep score with.** The data has no prices, balances, counts of giving or records of who didn't come, and tests check that it never will.
- **Agreements that also set up the tool.** Accords are signed words that configure the app, grow from one another like a family of licences, and pass their safety rules down to every accord beneath them.

Two ideas go further and are still research: signing an agreement's meaning rather than its words, so no translation can soften it, and Selewa, a shared language that agreements can be written in.

## Where things stand

There is no code yet. Everything here is a draft: the Charter (now at version 3), the accords, the RFCs and the design. The work is spec first, so every behavior is written down and checkable before anything is built.

The first release, v0, does exactly what the Charter needs and nothing more: identity, joining a circle, signing the Charter, proposals, needs and offers, export, and one hearth per circle. It ships the Charter and three everyday accords: Mutual Aid, Gifting and Work Day. It gets there in gated steps, each of which must pass before the next begins:

1. Specs first
2. A spike with two phones and one hearth
3. The Rust core library
4. Native Git hosting, so this repository can move onto Concordance itself
5. The app
6. The hearth image
7. A pilot with three local groups for three months

The full plan, with each step's gate, the planning checklist and the open questions, is in [`design/plan.md`](design/plan.md). The architecture is in [`design/design-2026-11-23.md`](design/design-2026-11-23.md), and the big choices so far (Iroh, Tauri, native Git hosting, licences, RFC naming) are recorded in [`decisions/`](decisions/).

The repository is on GitHub only as a temporary bootstrap. It moves to Concordance once native Git hosting works (see [decision 0001](decisions/0001-bootstrap-on-github.md)).

## Where things are

| Path | What it holds |
| --- | --- |
| [`accords/`](accords/) | The Charter (root accord) and other accords, one folder each |
| [`rfc/`](rfc/) | Requests for Comments: the process ([RFC 0](rfc/0000-process.md)) and draft specifications |
| [`design/`](design/) | The working plan, the current design document and working notes |
| [`decisions/`](decisions/) | Decision records for major choices |
| [`stories/`](stories/) | Stories that carry the idea |
| [`spec/`](spec/) | Protocol specs, behavior specs and conformance vectors (to come) |
| `core/`, `app/`, `hearth/`, `sim/` | Code: the Rust core, the app, the hearth image and the network simulator (to come) |
| [`SOURCES.md`](SOURCES.md) | Sources and acknowledgements: the traditions, research and writing Concordance draws on |

## Taking part

Anyone may contribute: code, specs, accords, translations, stories, or comments on draft RFCs. Some good places to start:

- **Read the Charter** and tell us what is unclear, or what doesn't fit where you live.
- **Comment on a draft RFC** in [`rfc/drafts/`](rfc/drafts/), or help with the next specs in the plan: identity, device delegation, records and Charter signing.
- **Answer an open question** from the [plan](design/plan.md#open-questions).
- **Write a story** of care in your own place.

Changes to the Charter and accords are agreed the way the Charter says: listening first, then agreement everyone taking part can live with. Each commit carries a sign-off line (`git commit -s`), which signs the Charter Gift accord. [`CONTRIBUTING.md`](CONTRIBUTING.md) has the details.

## Charter Gift

Concordance belongs to the concordant. Everything here, code and documents alike, is given freely to anyone who keeps the Charter, under the Concordance Charter Gift: use it, change it and share it, and pass it on the same way. The name Concordance carries no trademark. Contributions are given on the same terms. See [`CHARTER-GIFT.md`](CHARTER-GIFT.md) and the [Charter Gift accord](accords/charter-gift/).
