# Inwardis — Feedback & Roadmap

Welcome to the public home for **Inwardis** planning and community feedback.

**[Inwardis](https://inwardis.com)** is the backbone your agent factory runs on. When AI agents
build your software, Inwardis holds the work, the rules and the record: who changed what, why, and
what is still open. Agents read and write it over [MCP](https://inwardis.com/mcp.html), each change
attributed to the agent that made it and versioned in git; people work in the same model in the
browser and in VS Code. Your agents keep running where they run: Inwardis does not start or schedule
them, it is what they share. See [the agent factory](https://inwardis.com/factory.html).

Underneath is a hierarchical model: elements contain sub-elements, so an agent reads the overview and
descends only where its task is, and the same model is a full modelling tool with C4, UML, database
and BPMN views ([for architects](https://inwardis.com/architects.html)). It runs on your own
infrastructure via Docker; your data stays there.

> **This repo has no product source code.** Inwardis is developed privately. This repository
> exists so the roadmap is visible and anyone can report bugs or request features in the open.

## What's here

- **[INSTALL.md](INSTALL.md)** — how to install Inwardis (Docker Compose, the three secrets,
  email setup for login codes, every environment variable).
- **[ROADMAP.md](ROADMAP.md)** — where the product is heading (available now / next / later).
- **[METHOD.md](METHOD.md)** — *Working model-first*: the practice Inwardis is built with, and the
  one the product teaches the AI agents that work in a model. Optional, and generated from the
  product manual — take the parts that fit.
- **[agents/claude-code/](agents/claude-code/)** — small, optional Claude Code hooks for people who
  let an agent work on a model: a reminder to leave a summary when changes have piled up. Files you
  can read, download and run; the product's test suite runs the same ones.
- **[agents/recipes/](agents/recipes/)** — prompts for an agent that holds the Inwardis MCP server and
  another tool's: the first brings a ticket tracker's comments onto the items that link to them
  (tracker → model only, de-duplicated by the comment's permanent link).
- **Issues** — [report a bug](https://github.com/inwardis/feedback/issues/new?template=bug_report.yml)
  or [request a feature](https://github.com/inwardis/feedback/issues/new?template=feature_request.yml).
- **[Discussions](https://github.com/inwardis/feedback/discussions)** — questions, ideas, and
  show-and-tell (if enabled).

## How to help us prioritize

- **👍 react** to issues you care about — we rank by reactions and impact, not just recency.
- **Search first** — add to an existing issue rather than opening a duplicate.
- **Be specific** — versions, steps, and screenshots turn a report into a fix.

## Useful links

- Website & docs: https://inwardis.com
- User manual: also built into the app (the **? Help** button).

See **[CONTRIBUTING.md](CONTRIBUTING.md)** before opening an issue, and our
**[Code of Conduct](CODE_OF_CONDUCT.md)**.
