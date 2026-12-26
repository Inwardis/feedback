# Changelog

All notable changes to Inwardis, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are the image tags you
install.

The newest version is described in full. Every earlier version is listed with a one-line
summary of the areas it changed. This file is what the downloads page, the releases page and
the in-product *What's New* page show, and it is written for the people who install the
product, not for its developers.

## [1.0.61] - 2026-12-26

What changed since 1.0.60: an agent factory kit sets up the register that several agents work from, and
two agents can no longer claim the same item.

Areas: agents, templates

### Added

- **Agent factory kit.** *Create Project → Agent factory kit* (or one call from an agent) sets up the
  register several agents work from: *Work*, *Test runs*, *Lessons*, *Findings* and *Decisions & rules*,
  each with a board and its writing rules.
- **Work items and test runs in the Issues template.** A work item has an owner, a claim, a status and a
  budget; a test run holds the evidence for it.
- **Help page *Running an Agent Factory*.** Who does what, how an item is claimed, how a result is
  recorded, and what factories learn the hard way. Agents read the same page with `learn`.

### Fixed

- **Only one agent gets a claim.** When two agents wrote to the same element at the same moment, each
  saying which version it had read, both could succeed. Now one succeeds and the other is told that
  the element has changed.
- **Looking up a deleted element works again.** An agent that asked for the element behind an old id
  got an error when the element had been deleted; it is now told that it was deleted.

## [1.0.60] - 2026-12-23

Changes to code references and security.

## [1.0.59] - 2026-12-23

Changes to code references. Security updates.

## [1.0.58] - 2026-12-22

Changes to navigation and toolbar.

## [1.0.57] - 2026-12-22

Changes to navigation, activity and versioning. Security updates.

## [1.0.55] - 2026-12-21

Changes to navigation, quick links, permissions and model health.

## [1.0.54] - 2026-12-19

Changes to toolbar, notices and navigation.

## [1.0.53] - 2026-12-19

Changes to navigation.

## [1.0.52] - 2026-12-18

Changes to activity and navigation.

## [1.0.51] - 2026-12-18

Changes to appearance and navigation.

## [1.0.50] - 2026-12-18

Changes to screen layouts.

## [1.0.49] - 2026-12-17

Changes to screen layouts and board.

## [1.0.48] - 2026-12-17

Changes to import and export.

## [1.0.47] - 2026-12-17

Changes to toolbar and admin.

## [1.0.46] - 2026-12-15

Changes to Jira and agents.

## [1.0.45] - 2026-12-14

Changes to Jira and import.

## [1.0.44] - 2026-12-14

Changes to appearance.

## [1.0.43] - 2026-12-14

Changes to help.

## [1.0.42] - 2026-12-14

Changes to sharing and access.

## [1.0.41] - 2026-12-14

Changes to sharing and access.

## [1.0.40] - 2026-12-12

Changes to activity and version history.

## [1.0.39] - 2026-12-11

Changes to views, cross-project references and agents over MCP.

## [1.0.38] - 2026-12-10

Changes to agents over MCP and Claude Code hooks.

## [1.0.37] - 2026-12-10

Changes to comments and review.

## [1.0.36] - 2026-12-10

Changes to sharing and access and agents over MCP.

## [1.0.35] - 2026-12-02

Changes to explorer badges, VS Code extension and agents over MCP.

## [1.0.34] - 2026-12-02

Changes to model health, templates and security. Security updates.

## [1.0.32] - 2026-11-28

Changes to the issues and git templates.

## [1.0.31] - 2026-11-28

Changes to agents over MCP.

## [1.0.30] - 2026-11-28

Changes to agents over MCP and the issues template.

## [1.0.29] - 2026-11-28

Changes to agents over MCP and the issues template.

## [1.0.28] - 2026-11-27

Changes to explorer filters, saved filters and agents over MCP.

## [1.0.27] - 2026-11-26

Changes to projects and sharing, invitations, real-time collaboration and project notices.

## [1.0.26] - 2026-11-26

Changes to projects and sharing, invitations and real-time collaboration.

## [1.0.25] - 2026-11-25

Changes to real-time collaboration, installation and sign-in.

## [1.0.24] - 2026-11-25

Changes to API keys, the MCP server, the activity trail, agent hooks and the VS Code extension.

## [1.0.23] - 2026-11-18

Changes to import, API keys, the MCP server and agent hooks.

## [1.0.22] - 2026-10-28

Changes to comments and the MCP server.

## [1.0.21] - 2026-10-24

Changes to the MCP server and the canvas.

## [1.0.20] - 2026-10-23

Changes to the MCP server.

## [1.0.19] - 2026-10-23

Changes to the MCP server, the canvas and collaboration.

## [1.0.18] - 2026-10-17

Changes to administration.

## [1.0.17] - 2026-10-15

Changes to the canvas.

## [1.0.16] - 2026-10-15

Changes to the MCP server, templates and the VS Code extension.

## [1.0.15] - 2026-10-13

Changes to the MCP server, the canvas and the VS Code extension.

## [1.0.14] - 2026-10-07

Changes to the MCP server. Security updates.

## [1.0.13] - 2026-10-07

Changes to templates, the canvas and the MCP server. Security updates.

## [1.0.12] - 2026-10-06

Changes to the canvas, templates and the MCP server. Security updates.

## [1.0.11] - 2026-10-04

Changes to the canvas, the MCP server and templates.

## [1.0.10] - 2026-10-03

Changes to the MCP server, the canvas, import/export and the VS Code extension. Security updates.

## [1.0.9] - 2026-09-30

Changes to the MCP server, import/export and administration. Security updates.

## [1.0.6] - 2026-09-28

Changes to versioning, the MCP server, the VS Code extension and administration.

## [1.0.5] - 2026-09-24

Changes to the canvas.

## [1.0.4] - 2026-09-24

Changes to the canvas.

## [1.0.3] - 2026-09-24

Changes to the canvas and the VS Code extension.

## [1.0.1] - 2026-09-23

Changes to versioning, templates, the MCP server and the canvas.

## [1.0.0-rc.80] - 2026-09-23

Changes to administration.

## [1.0.0] - 2026-09-23

The first production release.

## [1.0.0-rc.79] - 2026-09-23

Changes to versioning.

## [1.0.0-rc.78] - 2026-09-23

Changes to import/export and search.

## [1.0.0-rc.77] - 2026-09-22

Changes to templates and import/export.

## [1.0.0-rc.76] - 2026-09-22

Changes to the MCP server, versioning and import/export.

## [1.0.0-rc.75] - 2026-09-21

Changes to the canvas, administration and help.

## [1.0.0-rc.74] - 2026-09-21

Changes to the MCP server, versioning, collaboration and administration.

## [1.0.0-rc.73] - 2026-09-21

Changes to the MCP server, collaboration and the canvas.

## [1.0.0-rc.72] - 2026-09-20

Changes to the VS Code extension and help.

## [1.0.0-rc.71] - 2026-09-20

Changes to the VS Code extension, administration and help.

## [1.0.0-rc.70] - 2026-09-20

Changes to the MCP server.

## [1.0.0-rc.69] - 2026-09-20

Changes to the canvas, the MCP server and versioning.

## [1.0.0-rc.68] - 2026-09-19

Changes to the canvas and the MCP server.

## [1.0.0-rc.67] - 2026-09-19

Changes to the MCP server and templates.

## [1.0.0-rc.66] - 2026-09-19

Changes to the MCP server, collaboration, the canvas and templates.

## [1.0.0-rc.65] - 2026-09-15

Changes to the MCP server and the canvas.

## [1.0.0-rc.64] - 2026-09-15

Changes to the canvas, the MCP server and collaboration.

## [1.0.0-rc.63] - 2026-09-14

Changes to the canvas, collaboration and administration.

## [1.0.0-rc.62] - 2026-09-14

Changes to the MCP server, templates, import/export and collaboration.

## [1.0.0-rc.61] - 2026-09-14

Changes to collaboration and the canvas.

## [1.0.0-rc.60] - 2026-09-14

Changes to collaboration.

## [1.0.0-rc.59] - 2026-09-14

Changes to the MCP server.

## [1.0.0-rc.58] - 2026-09-13

Changes to the MCP server.

## [1.0.0-rc.57] - 2026-09-13

Changes to the MCP server.

## [1.0.0-rc.56] - 2026-09-13

Changes to the canvas and templates.

## [1.0.0-rc.55] - 2026-09-13

Changes to the MCP server, the canvas and import/export.

## [1.0.0-rc.54] - 2026-09-12

Changes to versioning.

## [1.0.0-rc.53] - 2026-09-12

Changes to the MCP server.

## [1.0.0-rc.52] - 2026-09-12

Changes to the MCP server and the VS Code extension.

## [1.0.0-rc.51] - 2026-09-12

Changes to the VS Code extension and the MCP server.

## [1.0.0-rc.50] - 2026-09-11

Changes to the canvas and versioning.

## [1.0.0-rc.49] - 2026-09-11

Changes to the canvas.

## [1.0.0-rc.48] - 2026-09-11

Changes to the canvas and templates.

## [1.0.0-rc.47] - 2026-09-11

Changes to the canvas.

## [1.0.0-rc.46] - 2026-09-11

Changes to the canvas and import/export.

## [1.0.0-rc.45] - 2026-09-10

Changes to administration.

## [1.0.0-rc.44] - 2026-09-10

Changes to versioning and administration.

## [1.0.0-rc.43] - 2026-09-10

Maintenance and fixes.

## [1.0.0-rc.42] - 2026-09-10

Changes to the canvas.

## [1.0.0-rc.41] - 2026-09-10

Changes to collaboration.

## [1.0.0-rc.40] - 2026-09-10

Changes to the canvas.

## [1.0.0-rc.39] - 2026-09-10

Changes to the MCP server and the canvas.

## [1.0.0-rc.38] - 2026-09-10

Changes to the canvas.

## [1.0.0-rc.37] - 2026-09-09

Changes to the canvas and import/export.

## [1.0.0-rc.36] - 2026-09-09

Changes to versioning and administration.

## [1.0.0-rc.35] - 2026-09-09

Changes to the MCP server and collaboration.

## [1.0.0-rc.34] - 2026-09-09

Changes to the canvas and the MCP server.

## [1.0.0-rc.33] - 2026-09-09

Changes to collaboration, the MCP server and the canvas.

## [1.0.0-rc.32] - 2026-09-09

Changes to administration and versioning.

## [1.0.0-rc.31] - 2026-09-08

Changes to administration.

## [1.0.0-rc.30] - 2026-09-08

Changes to administration and the MCP server.

## [1.0.0-rc.29] - 2026-09-07

Changes to the canvas and templates.

## [1.0.0-rc.28] - 2026-09-07

Changes to the MCP server.

## [1.0.0-rc.27] - 2026-09-07

Changes to the MCP server, the VS Code extension and administration.

## [1.0.0-rc.26] - 2026-09-07

Changes to the VS Code extension.

## [1.0.0-rc.25] - 2026-09-07

Changes to the MCP server and import/export.

## [1.0.0-rc.24] - 2026-09-07

Changes to the MCP server.

## [1.0.0-rc.23] - 2026-09-07

Changes to the canvas.

## [1.0.0-rc.22] - 2026-09-07

Changes to the canvas.

## [1.0.0-rc.21] - 2026-09-07

Changes to the canvas, the MCP server, templates and versioning.

## [1.0.0-rc.20] - 2026-09-04

Changes to templates, versioning and administration.

## [1.0.0-rc.17] - 2026-09-04

Changes to import/export.

## [1.0.0-rc.16] - 2026-09-04

Changes to import/export.

## [1.0.0-rc.15] - 2026-09-04

Changes to versioning and the MCP server.

## [1.0.0-rc.13] - 2026-09-03

Changes to the MCP server and the VS Code extension.

## [1.0.0-rc.12] - 2026-09-03

Changes to the canvas.

## [1.0.0-rc.11] - 2026-09-03

Changes to the canvas, import/export and administration.

## [1.0.0-rc.10] - 2026-09-03

Changes to administration, templates and help.

## [1.0.0-rc.9] - 2026-09-03

Changes to versioning and help.

## [1.0.0-rc.8] - 2026-09-03

Changes to the MCP server and templates.

## [1.0.0-rc.7] - 2026-09-02

Changes to versioning, import/export and administration.

## [1.0.0-rc.6] - 2026-09-02

Changes to administration and templates.

## [1.0.0-rc.5] - 2026-09-02

Changes to administration.

## [1.0.0-rc.1] … [1.0.0-rc.4] - 2026-09-02 — withdrawn

First builds published through the download channel. All four carry a seeded development
administrator and must not be installed; rc.3 introduced first-registrant-becomes-admin,
rc.4 the alpha front door. Superseded by rc.5.
