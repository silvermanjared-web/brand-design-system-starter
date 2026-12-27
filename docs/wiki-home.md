# Design system starter

This is the original implementation guide. For a new project, start with the [brand context system](https://github.com/silvermanjared-web/brand-context-system). For the portfolio’s typography, palette, and editorial guidance, see [Jared Silverman’s brand guide](https://github.com/silvermanjared-web/growth-architecture-os/tree/main/08-brand-and-voice).

## What this project does

Brand Design System Starter converts brand context into:

- design tokens
- CSS custom properties
- color, typography, spacing, and accessibility foundations
- component documentation
- AI-assisted handoff instructions
- reusable examples for front-end implementation

The goal is not to replace a mature design system. The goal is to create a practical starter structure that makes brand execution easier to repeat.

## Which button belongs on the page?

The [current project](https://github.com/silvermanjared-web/brand-context-system/blob/main/proof-points.md) follows a design decision from the brief into code. This earlier example uses its own palette.

1. Read the [button specification](../components/button/README.md). Does the label tell someone what happens next?
2. Compare the [original token values](../design-tokens/tokens.json) with the [generated CSS](../design-tokens/tokens.css).
3. Check [contrast and keyboard focus](../foundations/accessibility.md) before handing off the design.

The [build script](../scripts/build-css-tokens.js) reads this starter’s `value` and `type` fields. The [Design Tokens Format Module 2025.10](https://www.designtokens.org/tr/2025.10/format/) documents the published format for comparison.

## Component workflow

Each component spec should explain:

- purpose
- usage guidance
- token dependencies
- accessibility notes
- content rules
- implementation considerations

The starter currently includes Button, Card, Hero, and Form component specs. Additional components can follow the same pattern.

## AI handoff workflow

Use the Claude handoff file as the operating instructions for AI-assisted work. It tells the assistant how to read the repo, respect the token system, avoid inventing unsupported brand rules, and keep implementation aligned with the documented foundations.

A good AI handoff should include:

- what brand or product the system is for
- what files should be treated as source of truth
- what component or layout needs to be built
- what assets are official
- what constraints must be preserved
- what output format is expected

## What good looks like

A strong implementation should be brand-consistent, token-aware, accessible by default, easy to inspect, easy to hand off, and clear enough for both humans and AI tools.

The practical test: someone should be able to open the repo and understand how to build a small branded front-end surface without needing a long verbal explanation.

## Relationship to Growth Architecture OS

[Growth Architecture OS](https://github.com/silvermanjared-web/growth-architecture-os) connects design choices with the campaigns and customer journeys they support.
