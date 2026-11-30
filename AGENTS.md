# Instructions for coding agents
- Read README.md and docs/ProofOfConcept.md first. Do not start the WPF implementation until the owner approves the PoC results.
- Use C#, .NET 10, WPF, CommunityToolkit.Mvvm, Microsoft.Extensions.DependencyInjection, nullable reference types and xUnit. Syncfusion WPF is proposed; verify license availability. Keep code-behind minimal. Use English identifiers and comments; Dutch UI and user-facing documentation.
- Keep provider implementations independent of UI and persistence. Use async I/O, cancellation tokens, bounded timeouts and injectable TimeProvider.
- Verify protocol methods and schemas against the installed Codex version and official documentation. Never invent fields or treat token counts as subscription percentages.
- Never read, export, log or commit authentication tokens, cookies, credentials, conversation contents or raw session logs. Use the existing supported authentication flow. No paid API calls, model prompts, scraping or private endpoints without explicit approval.
- Distinguish unavailable, stale, estimated and measured values. Never display unknown as zero. Use UTC for storage and local time for display.
- Run build and tests after changes; report commands and actual results. Do not claim tests passed without running them.
- Keep changes small. No push, deployment, Jira mutation or external publication without approval. Use Jira keys in commits when assigned.
- Before each phase, state the intended scope. Stop at the PoC decision gate; document unresolved questions and evidence.
