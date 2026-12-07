# Operational Runbooks

> The machine spirit is not malfunctioning.
> It is merely awaiting proper instruction.
> And yes, it will laugh at you for not taking the 3-2-1 principle seriously.

## Recovery Philosophy

1. Diagnose before modifying.
    a. Occam's Razor is essential for rapid, accurate diagnosis. Begin with the simplest hypothesis.
    b. Change exactly one variable at a time during testing to minimize confounding variables.
2. Preserve existing data whenever possible.
3. Restore service before optimizing configuration.
4. Verify recovery at both the infrastructure and application levels. Successful deployment does not necessarily indicate functional service.
5. Document the incident so it cannot happen again.

PROTIP: LLMs can be useful diagnostic tools for parsing large log files, identifying error patterns, correlating events, and translating cryptic error messages into actionable troubleshooting steps. Always validate suggested conclusions against the actual logs and system state. When in doubt, consult the documentation online before trusting the bot.
