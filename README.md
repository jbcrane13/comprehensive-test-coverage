# comprehensive-test-coverage

A Claude Code plugin that packages the **comprehensive-test-coverage** skill: a universal test coverage methodology for SwiftUI apps that focuses on user outcomes over code-coverage metrics.

The skill helps eliminate "tests pass but feature is broken" scenarios through end-to-end journey validation, cross-platform workflows, and real service integration (SwiftData + CloudKit, iOS ↔ macOS data exchange, multi-step user journeys).

## What's Inside

- `skills/comprehensive-test-coverage/SKILL.md` — main skill instructions
- `skills/comprehensive-test-coverage/references/`
  - `universal-swiftui-testing.md`
  - `cross-platform-testing.md`
  - `user-journey-patterns.md`

## Installation

### From a marketplace repo

```
/plugin marketplace add <owner>/<marketplace-repo>
/plugin install comprehensive-test-coverage@<marketplace-name>
```

### Directly from this repo

```
/plugin marketplace add <owner>/comprehensive-test-coverage
/plugin install comprehensive-test-coverage@comprehensive-test-coverage-dev
```

Restart Claude Code after installing.

## When the Skill Activates

Claude invokes the skill automatically when:

- Working with any SwiftUI app that has complex user workflows
- Tests pass but user-reported bugs show broken workflows
- Apps use SwiftData + CloudKit sync
- Cross-platform (iOS + macOS) data exchange is involved
- Multi-step user journeys span several views
- Preparing for a major release where UX validation matters

## Versioning

Semantic versioning. See `.claude-plugin/plugin.json` for the current version.

## License

MIT
