# Contributing to Human-Owned AI Operations

Contributions that make this starter clearer, safer, or easier to adopt are welcome. We value practical operational lessons over theoretical frameworks.

## What Belongs in Upstream Contributions

Following the NoSaaS **SAID** principle (**Share — Adopt — Improve — Discover**; see [EVOLUTION.md](EVOLUTION.md)), good upstream contributions typically come from real-world friction:

- **Sharper authority boundaries** in role charters or development station specs after observing an agent failure mode.
- **Better verification checks** in [business/decisions/TEMPLATE.md](business/decisions/TEMPLATE.md) or [development/CONTRACT.md](development/CONTRACT.md).
- **Additional synthetic examples** showing concrete workflows (agency delivery, product operations, incident post-mortems) using the existing directory structure.
- **Integration guides** for additional open-source agent runtimes alongside [integrations/openhands/README.md](integrations/openhands/README.md), keeping the core repository model-independent and runtime-independent.
- **Clarity and link fixes** that reduce onboarding time.

## What We Decline

- Vendor-locked schemas that break plain Markdown readability or standard Git workflows.
- Permanent multi-agent committee topologies or autonomous agent-to-agent chat loops where a single fresh session and written artifact suffice.
- Unverified performance claims, synthetic benchmarks presented as real outcomes, or marketing copy.
- Proprietary scripts, telemetry hooks, or runtime package dependencies in the core templates.
- Any pull request containing real company data, client names, financial records, internal URLs, or credentials.

## Quality Checklist Before Opening a Pull Request

1. **Sanitize real data**: Every example must be explicitly synthetic. Never paste verbatim excerpts from a private operational repository.
2. **Respect operational line limits**:
   - `business/company/SNAPSHOT.md` must stay at or under **120 lines**.
   - Each `business/roles/<role>/STATE.md` must stay at or under **80 lines**.
3. **Check relative links**: All internal links must use relative paths and resolve to existing files or headings.
4. **Verify arithmetic, tier thresholds, and dates**:
   - Recompute every margin, cost, hour sum, and percentage in synthetic examples from a single set of inputs (rounding only for display).
   - Classify Decision Cards (`Routine`, `Material`, `Critical`) by the **highest trigger across aggregate commitment**, never per-client slices.
   - Ensure baseline snapshot dates and post-baseline epilogue dates do not contradict each other across linked files.
5. **Match editorial style**:
   - Write in direct, specific, professional English without filler or artificial emphasis.
   - Explain trade-offs honestly.
   - Do not put trailing periods at the end of Markdown headings or diagram titles.
   - Clearly label whether new documentation is a ready-to-use Markdown template, an integration guide, or a reference specification requiring local implementation.

## Submitting Changes

1. Fork the repository and create a focused branch for one logical improvement.
2. Describe the real operational problem your change addresses and the trade-off it makes.
3. Open a pull request against `main`.

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](LICENSE).
