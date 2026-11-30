# Provenance

- Original author or organization: Theo Browne / t3dotgg
- Original source URL: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/full-send
- Upstream revision or release: `1085050f3baed1ac724caa4a8166145fb2ac88af` plus the local modifications below
- License and license file: MIT; [LICENSE](LICENSE)
- Date imported: 2026-10-29
- Last reviewed: 2026-10-29 (structural validation only)
- Maintainer: ClockworkDigital
- Compatible agent tools and prerequisites: Intended for Codex and Claude Code; Git and authenticated GitHub CLI for PR workflows; Python 3.10+ for babysit-pr; provider-specific subagent access for council, astra-loop, and full-send's Astra routing. T3-specific tools require host equivalents elsewhere.
- Review status: pending
- Review notes and validation performed: Source-copy equality, skill frontmatter validation, local Markdown links, and naming consistency checked during import. No live PR, merge, or cross-provider workflow was exercised; full behavioral review remains pending. Instructions can authorize GitHub mutations when invoked; importing does not execute them.
- Local modifications: Preserves local security-task routing to an Astra agent and Implement step wording; restores full-send naming and corrects invocation metadata.
