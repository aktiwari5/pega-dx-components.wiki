# 🧩 pega-dx-components
### Last-mile UI for Pega Constellation: built only where out-of-the-box stops

> **Out-of-the-box first. Custom only when the last mile demands it.**
> A small, opinionated set of Constellation DX components for case-heavy work in healthcare and insurance, each one built to earn its place.

---

## Why this repo exists

Pega Constellation is deliberately prescriptive. Most UI needs are met by configuration in App Studio, and that is a feature, not a limitation. But real case work has a "last mile": a few moments where users need something the standard library doesn't offer.

Constellation DX components exist for exactly that gap. They are React extensions built with the **Constellation DX Component Builder (DXCB)** and published back to Pega Infinity, where low-code developers can configure them like any other component.

There is a catch, and it shapes this whole repo. From **Pega Platform '26**, using a custom DX component raises a **guardrail warning**. It reminds teams that custom UI can add risk to maintainability, accessibility, usability and security.

So every component here has to pass one test:

> **Does this component earn its guardrail warning?**

---

## The "Earn It" test

Before a component is built, it must answer **yes** to all five:

| # | Question | Why it matters |
|---|----------|----------------|
| 1 | Is there **no** out-of-the-box way to meet the need, including the Constellation UI Gallery? | Avoids rebuilding what already exists |
| 2 | Does it solve a **repeatable** problem, not one screen's quirk? | Reuse justifies maintenance |
| 3 | Does all **business logic stay in the case**, not in the UI? | Keeps Pega the system of record |
| 4 | Is it **accessible** (keyboard, screen reader, never colour alone)? | Accessibility is not optional |
| 5 | Can it survive a **platform upgrade** with minimal change? | Custom code you can't upgrade is debt |

---

## The lineup

| Component | Type | The last-mile problem it solves |
|-----------|------|---------------------------------|
| ⏱️ **SLA Pulse** | Widget (case utilities) | Case workers can't *feel* a deadline in a date field. SLA Pulse shows a live regulatory clock (for example, 72-hour expedited vs 7-day standard decisions) with plain-language urgency text, not just colour. |
| 🔒 **Secure Reveal** | Field | Sensitive identifiers (member IDs, account numbers) are masked by default. They are revealed only on an explicit action, with an optional reason, and re-masked automatically after a short time. |
| 🧠 **Agent Trace** | Widget | As AI agents start working cases, reviewers need to see *what the agent did and why*. Agent Trace shows each agent step, tool used, evidence cited and the point of human hand-off as a readable timeline. |

**Backlog ideas:** a code-lookup field with type-ahead over a data page, and a multi-step progress presentation component.

> ⚠️ **Honest note on Secure Reveal:** masking in the UI is a *usability and privacy-by-default* aid, not a security control. Real protection lives on the server, in access roles, attribute-based access and field-level security. The UI should never receive data the user is not allowed to see.

---

## How it fits together

```mermaid
flowchart LR
    A[Pega Infinity case & data pages] -->|PCore / PConnect APIs| B[DX component - React + Cosmos]
    B --> C[App Studio: configured by low-code devs]
    D[Python toolbelt] -.->|synthetic data & mock APIs| B
    D -.->|checks before publish| B
```

**Why React *and* Python?**

- **React (TypeScript)** is the component itself. This is what runs inside Constellation.
- **Python** is the companion toolbelt. It never runs inside the UI. It is used for:
  - generating **synthetic** case data for local development and Storybook
  - a lightweight **mock API** so components can be built without a live server
  - **pre-publish checks** (for example, flagging hard-coded labels, missing ARIA attributes or sample data that looks like real identifiers)

---

## Design principles

1. **Case is king.** Components display and capture; the case decides.
2. **Data through data pages.** No direct calls to back-end systems from the UI.
3. **Cosmos or nothing.** Use Pega's design system for look, behaviour and theming, so components feel native.
4. **Accessible by default.** Keyboard paths, labels and screen-reader text are part of "done", not polish.
5. **Localisable.** No hard-coded user-facing strings.
6. **Synthetic data only.** No real member, patient or client data anywhere in this repo.
7. **Small and boring.** Each component does one thing well and is easy to delete if the platform catches up.

---

## Repository layout (planned)

```
pega-dx-components/
├── components/
│   ├── sla-pulse/          # Widget
│   ├── secure-reveal/      # Field
│   └── agent-trace/        # Widget
├── toolbelt/               # Python: synthetic data, mock API, pre-publish checks
├── docs/
│   ├── adr/                # architecture decision records
│   └── earn-it/            # the "Earn It" review for each component
└── README.md
```

---

## Roadmap

- [ ] Set up DXCB project and local Storybook
- [ ] Python toolbelt: synthetic data + mock API
- [ ] **SLA Pulse** v0.1
- [ ] **Secure Reveal** v0.1
- [ ] **Agent Trace** v0.1
- [ ] Accessibility review for each component
- [ ] Demo videos and write-ups

---

## Wiki pages (coming soon)

- **Getting Started**: tooling, DXCB setup, running locally
- **The Earn It Test**: how each component was justified
- **Component Guides**: one page per component
- **Lessons Learned**: what worked, what didn't, what the platform now does out of the box

---

## Disclaimer

This is a personal learning and portfolio project. It is **not affiliated with, endorsed by or supported by Pegasystems Inc.** "Pega", "Pega Infinity" and "Constellation" are trademarks of Pegasystems Inc. All data is synthetic. No client or employer code, data or designs are used. Components are provided as-is; test thoroughly before any real use.

**Related work:** Pega's open-source **Constellation UI Gallery** offers ready-made components and is the first place to look before building anything new.

---

*Built in public by [Ajit Tiwari](https://github.com/aktiwari5) · #BuildAIWithAjit*