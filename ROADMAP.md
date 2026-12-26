# Inwardis Roadmap

Inwardis is the backbone your agent factory runs on: the one model AI agents and people keep the
system, the work and the rules in. It is built on one idea: **everything is a
hierarchy** — elements contain sub-elements, so you model a system once and drill down through it
at every level of detail. Diagrams, documentation and exports are projections of that model,
generated rather than maintained by hand.

Two kinds of reader work in the same model: **people**, through the canvas, the explorer and a
VS Code drive — and **AI agents**, through MCP, browsing layer by layer and following relations
instead of swallowing the whole model at once. Both can update it.

This is our public roadmap. It shows the direction of the product, not committed dates.
Priorities shift with your feedback — **[open an issue](https://github.com/inwardis/feedback/issues/new/choose)**
or 👍 an existing one to help us rank what's next.

---

## ✅ Available now

The core product - people and agents share all of it:

- **Hierarchical modelling** — model vs view separation, drill-down, view anchors, multi-view.
- **26 built-in templates** — Simple Drawing, Database Design, Flowchart, Infrastructure,
  UML Class, API Design, C4 Model, Event-Driven Architecture, Deployment Topology, Mind Map,
  JSON Structure, UML State Machine, Issues, BPMN Process, UML Use Case, UML Activity, Git,
  Org Chart, Capability Map, Concept Map, Requirements, Risk Register, Business Model Canvas,
  Storyboard (a workflow as one picture), Infographics (icon figures in a bright palette for
  slides and web pages), and an icon-based Deployment template.
- **Author your own templates** — a YAML DSL for domains, shapes, properties, and rules,
  including custom SVG shapes.
- **Dual authoring** — drag-and-drop canvas *and* a human-readable textual language (ITL).
- **Import** — Markdown notes folders, OpenAPI/Swagger, JSON samples, XMI (UML), draw.io, Mermaid, CSV, C4 DSL, Jira projects (tickets, comments, attachments; re-runnable).
- **Export** — SVG, PNG, JSON, YAML, Markdown, Mermaid, and ITL round-trip.
- **Versioning** — Git-backed history, diffs, preview, restore, remote push/merge — and several installs joining one repository, ids kept.
- **Sharing & access** — projects, organizations, teams, public links, and effective-access
  visibility.
- **Real-time collaboration** — several people edit one project live and see each other's
  presence; chosen per project, and every save is still a git version.
- **Accounts** — built-in auth with email MFA, plus optional OIDC single sign-on (Keycloak,
  Azure AD, …) for on-premise.
- **AI-assisted modelling** — a built-in MCP server with **64 tools**: agents read the model
  layer by layer, follow incoming and outgoing relations, search names, types and notes across
  the workspace, create and correct elements, relations and views, lay out, render, import and
  export. Scoped, revocable API keys; every call rate-limited and audited.
- **Agent factory kit** — one click sets up the register several agents work from: work items with
  a claim, a status and a budget, test runs with their evidence, and lessons. The scripts and
  agent definitions that go with it are in the open
  [starter kit](https://github.com/Inwardis/agent-factory-starter).
- **Model health** — a report that names the gaps a reader would trip over: unsummarised
  branches, unconnected elements, dangling references. It measures, it never blocks a write.
- **Readable outside the product** — a browsable Markdown documentation export, prose stored as
  `.md` files beside the element it describes, and server-rendered SVG with embeddable URLs.
- **VS Code extension** — mount a model as a virtual filesystem (`inwardis://`), browse it as
  folders and files, edit notes, search the model server-side, with live change updates. On the
  [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=inwardis.inwardis)
  and [Open VSX](https://open-vsx.org/extension/inwardis/inwardis), and bundled with every server.
- **Operations** — an admin panel, full workspace backup & restore, and built-in observability
  (metrics, structured logs, performance dashboard).
- **In-app help** — the complete user manual, searchable, right inside the app.
- **On-premise** — runs entirely on your infrastructure via Docker; your data never leaves it.

## 🔭 Coming — exploring

Direction, not commitments — your feedback moves these up or down:

- **For agent factories** — every change names *why* it was made; talk to your agents in the
  project's activity thread; rules the model can check; and a resident steward agent that reads
  the model nightly and comments, never edits; who is working where, and a
  morning digest per person.
- **Guided specification modelling** — domain packs that know what a complete specification
  contains, and an agent that interviews you to fill the gaps before the technical modelling starts.
- **Deeper XMI import** — more diagram types and dialect coverage.
- **Embeds & living documentation** — diagrams that stay in sync inside your docs.

---

*Something missing, or a rough edge to report?
**[Open an issue](https://github.com/inwardis/feedback/issues/new/choose)** — this repo is where
Inwardis planning and feedback happen in the open. (The product source is developed privately;
this repo is for the roadmap and your reports.)*
