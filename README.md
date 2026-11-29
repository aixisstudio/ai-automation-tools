**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# AI Automation Tools

Honest guide to automation platforms and AI-native workflow tools, with **four concrete recipes** you can build. Prices and plans change - this compares what matters structurally and tells you where to verify.

## Pick by control and hosting

| Tool | Model | Hosting | Strength | Catch |
|------|-------|---------|----------|-------|
| **n8n** | node graph, code nodes | cloud or self-host | most flexible, self-hostable, strong for AI agents | source-available (fair-code), not plain open source; you run and secure it |
| **Zapier** | linear zaps, huge app catalog | cloud only | most integrations, fastest for simple flows | cost scales with task volume; complex logic gets awkward |
| **Make** | visual scenarios with routing | cloud only | powerful data mapping per credit | operations metering takes time to predict |
| **Activepieces** | open-source automation | cloud or self-host | permissive license, growing catalog | smaller ecosystem |
| **Pipedream** | code-first workflows | cloud | developer friendly, real code steps | less visual |
| **Plain script + cron** | your code | anywhere | free, versioned, testable | you build the plumbing |

The hidden unit that sets your bill: **tasks, operations, credits or executions**. Estimate monthly volume before choosing; a flow that triggers on every email adds up.

Rule: if the automation is one API call and a schedule, write a script. Reach for a platform when you need many integrations, non-developers editing flows, or built-in retries and logs.

## Recipe 1: Lead capture with enrichment

1. Trigger: form submission or new row in a sheet.
2. Normalize and validate email and company (drop obvious spam with a filter node).
3. Enrich: look up company domain data via an enrichment API.
4. LLM step: classify intent (buying, support, spam) with a strict JSON output.
5. Route: high intent creates a CRM record and pings a channel; low intent goes to a nurture list.
6. Log every decision in a sheet for audit and tuning.

Good tools: n8n or Make for branching. Guard: send only needed fields to the LLM, never full personal data you do not need.

## Recipe 2: Support triage

1. Trigger: new ticket or email.
2. LLM classifies category and urgency and drafts a reply from your docs (retrieval, see [rag-resources](https://github.com/aixisstudio/rag-resources)).
3. Confidence below threshold -> human queue with the draft attached.
4. Confidence above threshold and low risk -> auto-reply, with an unobtrusive disclosure.
5. Weekly review of misrouted tickets feeds back into the prompt.

Guard: never auto-send for billing, legal or security topics. Humans approve irreversible actions.

## Recipe 3: Content pipeline

1. Trigger: new item in an RSS feed or a scheduled topic list.
2. Fetch the article text, strip boilerplate.
3. LLM summarizes with required citations and a length limit.
4. Human approval step (a message with approve/reject buttons).
5. Publish approved items to the blog or newsletter draft.

Guard: keep a human in the loop; unreviewed generated content hurts trust and search ranking.

## Recipe 4: Monitoring digest

1. Trigger: daily schedule.
2. Pull yesterday's errors, uptime checks and key metrics from your tools.
3. LLM writes a five-line digest: what changed, what is abnormal, what needs action.
4. Post to chat; escalate to on-call only above explicit thresholds computed in code, not by the model.

Guard: thresholds and alert decisions belong in deterministic code. The model explains; it does not decide whether to wake someone up.

## AI-native options

| Option | Use when |
|--------|----------|
| Agent frameworks ([awesome-ai-agents](https://github.com/aixisstudio/awesome-ai-agents)) | the logic needs reasoning loops, not fixed steps |
| MCP servers ([awesome-mcp-servers](https://github.com/aixisstudio/awesome-mcp-servers)) | you want assistants to operate your tools safely |
| Platform AI nodes (n8n, Zapier, Make) | AI is one step inside a mostly fixed flow |

## Security checklist for automations

- Store credentials in the platform's secret store, scope tokens to the minimum.
- Self-hosted? Keep it behind auth and updated; exposed automation servers are a favorite target.
- Treat inbound data as hostile: a malicious email can try to instruct your LLM step (prompt injection).
- Give automations their own accounts so a leak has a small blast radius.
- Watch the traffic: [Wiretap](https://github.com/aixisstudio/Wiretap) shows which hosts your self-hosted automation really talks to.

## Related from aiXis Studio

[llm-api-examples](https://github.com/aixisstudio/llm-api-examples) | [awesome-ai-agents](https://github.com/aixisstudio/awesome-ai-agents) | [ai-automation-tools](https://github.com/aixisstudio/ai-automation-tools) | [llm-app-gallery](https://github.com/aixisstudio/llm-app-gallery) | [awesome-local-llm](https://github.com/aixisstudio/awesome-local-llm) | **[Wiretap](https://github.com/aixisstudio/Wiretap)** - see what your apps send to these APIs.
