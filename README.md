# TestMachine Outcome Policies

A free MCP server that checks an AI agent's research before you see it. The agent does the work, sends the result and a log of the steps it took, and TestMachine says which criteria aren't met yet. The agent keeps going until the result passes.

No account or API key is needed.

## Policies

- **Purchase research:** a recommendation on a costly purchase that's hard to return, such as furniture or an appliance, based on what long-term owners report rather than marketing.

## Connect

Server address: `https://agents.testmachine.ai/mcp`

- **Cursor:** add the address under MCP servers, or install this repo as a plugin.
- **Claude:** add it as a custom connector (Customize → Connectors → Add → Custom → Web), with no sign-in. In Claude Code, install this plugin.
- **ChatGPT:** add it as a custom MCP server with no authentication.

## Try it

- "Using TestMachine's Purchase research policy, which sofa under $2,000 holds up best with a dog?"
- "Research a quiet dishwasher for a small kitchen under Purchase research."
- "Which standing desk do owners still like after a year? Use TestMachine Purchase research."

## Tools

- `start_outcome_policy`: starts work under a policy and returns its instructions and criteria.
- `submit_outcome_result`: sends the result and the work log, and returns what to fix or that it was accepted.

## Limits

Use is free, with a daily limit. When it's reached, the server says so; try again the next day.

## Privacy and support

TestMachine receives the task, the result and the work log so it can grade them. Don't include passwords, health details or payment card numbers.

- Privacy policy: https://testmachine.ai/privacy
- Terms: https://testmachine.ai/terms
- Support: support@testmachine.ai
- More: https://testmachine.ai

## License

Apache-2.0
