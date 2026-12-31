# Gaurav Chintakunta

**AI engineer building agents that are observable, bounded, and grounded in real workflows.**

MS Computer Science, University of Illinois Chicago (May 2026, GPA 3.89). I work on local-first AI, agent evaluation and observability, RAG, synthetic training data, and full-stack products in Python, Go and TypeScript. My fixes are merged into open-source AI tools like **Haystack** and **OpenSRE**.

Based in New Jersey · Open to full-time AI Engineer, ML Engineer and Software Engineer roles · OPT work authorization

[**Portfolio**](https://gauravch-code.github.io/Portfolio/) · [Email](mailto:gaurav.pvt25@gmail.com) · [LinkedIn](https://www.linkedin.com/in/gauravchintak/) · [Resume](https://gauravch-code.github.io/Portfolio/Gaurav_Resume.pdf?v=20261010-01553373)

---

## Featured work

Every project has a live, in-browser demo. No sign-up and no API key needed.

<table>
<tr>
<td width="50%" valign="top">

<a href="https://gauravch-code.github.io/winnow/"><img src="https://gauravch-code.github.io/Portfolio/assets/winnow.webp" alt="Winnow live demo" /></a>

### [Winnow](https://github.com/gauravch-code/winnow)
**Local-first AI inbox triage.** A scikit-learn + MiniLM classifier sorts mail in about 5 ms on CPU and calls a PydanticAI fallback only when it isn't confident. Corrections feed a guarded retraining loop, and every route comes with an explanation.

[**Live demo →**](https://gauravch-code.github.io/winnow/) · [Source](https://github.com/gauravch-code/winnow)

`Python` `FastAPI` `PydanticAI` `scikit-learn` `Sentence Transformers` `Postgres` `Next.js`

</td>
<td width="50%" valign="top">

<a href="https://gauravch-code.github.io/TraceGuard/"><img src="https://gauravch-code.github.io/Portfolio/assets/traceguard.webp" alt="TraceGuard live demo" /></a>

### [TraceGuard](https://github.com/gauravch-code/TraceGuard)
**An operations console for AI agents.** It records every run, exposes each step and tool call, and puts generated support drafts into a human review queue. External agents can send their own traces through an ingestion API.

[**Live demo →**](https://gauravch-code.github.io/TraceGuard/) · [Source](https://github.com/gauravch-code/TraceGuard)

`TypeScript` `Next.js` `OpenAI` `Cloudflare Workers` `D1` `Drizzle`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://gauravch-code.github.io/Agentic-SRE-Pipeline/"><img src="https://gauravch-code.github.io/Portfolio/assets/sre.webp" alt="Agentic SRE Pipeline live demo" /></a>

### [Agentic SRE Pipeline](https://github.com/gauravch-code/Agentic-SRE-Pipeline)
**Autonomous Kubernetes remediation with guardrails.** A Go watchdog polls Prometheus, and a CrewAI orchestrator gathers evidence through four allowlisted MCP tools. It restarts on the first alert and doubles the memory limit only if the problem recurs.

[**Live demo →**](https://gauravch-code.github.io/Agentic-SRE-Pipeline/) · [Source](https://github.com/gauravch-code/Agentic-SRE-Pipeline)

`Go` `Python` `CrewAI` `MCP` `Kubernetes` `Prometheus`

</td>
<td width="50%" valign="top">

<a href="https://gauravch-code.github.io/toolgen/"><img src="https://gauravch-code.github.io/Portfolio/assets/toolgen.webp" alt="Toolgen live demo" /></a>

### [Toolgen](https://github.com/gauravch-code/toolgen)
**Training data for tool-using agents.** It turns ToolBench schemas into grounded multi-turn conversations: an endpoint graph, connected tool chains, schema-valid mock execution with session state, and an LLM judge with a repair loop.

[**Live demo →**](https://gauravch-code.github.io/toolgen/) · [Source](https://github.com/gauravch-code/toolgen)

`Python` `Pydantic` `NetworkX` `OpenAI` `LLM-as-judge`

</td>
</tr>
</table>

---

## Open source

I find real bugs in AI tools, reproduce them, and ship the fix with a regression test.

<!-- oss:start -->
**24 merged PRs across 21 projects.** _Rebuilt daily from the GitHub API ([how](.github/workflows/update-readme.yml))._

| Project | Pull request | Merged |
|---|---|---|
| [**graphiti**](https://github.com/getzep/graphiti) ★ 34.1k | [Read every saga field in saga_node_ops.get_by_name](https://github.com/getzep/graphiti/pull/2338) | Dec 2026 |
| [**EverOS**](https://github.com/EverMind-AI/EverOS) ★ 14.2k | [Refuse a malformed uri instead of failing with a 500](https://github.com/EverMind-AI/EverOS/pull/805) | Dec 2026 |
| [**totemcli**](https://github.com/brandontautuan/totemcli) ★ 15 | [Fall back when Claude Code reports a usage or rate limit](https://github.com/brandontautuan/totemcli/pull/7) | Dec 2026 |
| [**unsloth**](https://github.com/unslothai/unsloth) ★ 86.2k | [Let remote users link server source folders](https://github.com/unslothai/unsloth/pull/14292) | Nov 2026 |
| [**bifrost**](https://github.com/maximhq/bifrost) ★ 10.8k | [: preserve cache-write TTL usage in Bedrock Invoke responses](https://github.com/maximhq/bifrost/pull/9205) | Nov 2026 |
| [**ablo**](https://github.com/Abloatai/ablo) ★ 39 | [Refuse a base URL that ends in an empty query or fragment](https://github.com/Abloatai/ablo/pull/26) | Nov 2026 |
| [**ablo**](https://github.com/Abloatai/ablo) ★ 39 | [Refuse claim timings that cannot hold a lease](https://github.com/Abloatai/ablo/pull/25) | Nov 2026 |
| [**plane-mcp-server**](https://github.com/makeplane/plane-mcp-server) ★ 389 | [Fix project template descriptions being dropped](https://github.com/makeplane/plane-mcp-server/pull/264) | Nov 2026 |
| [**sdk-typescript**](https://github.com/restatedev/sdk-typescript) ★ 130 | [Validate ctx.run retry attempt limits before execution](https://github.com/restatedev/sdk-typescript/pull/808) | Oct 2026 |
| [**crawlee-python**](https://github.com/apify/crawlee-python) ★ 9.8k | [Never reuse a retired session](https://github.com/apify/crawlee-python/pull/2348) | Oct 2026 |
| [**openclaw-plugin**](https://github.com/agentmail-to/openclaw-plugin) ★ 3 | [Fix HTML extraction with newer OpenClaw SDK exports](https://github.com/agentmail-to/openclaw-plugin/pull/21) | Oct 2026 |
| [**elevenlabs-python**](https://github.com/elevenlabs/elevenlabs-python) ★ 3.2k | [Report conversation disconnection details](https://github.com/elevenlabs/elevenlabs-python/pull/907) | Oct 2026 |
| [**haystack**](https://github.com/deepset-ai/haystack) ★ 27.4k | [Preserve PowerPoint field text when extracting links](https://github.com/deepset-ai/haystack/pull/13377) | Oct 2026 |
| [**posthog-js**](https://github.com/PostHog/posthog-js) ★ 731 | [Support Kotlin Gradle files in the Expo plugin](https://github.com/PostHog/posthog-js/pull/5283) | Oct 2026 |
| [**cmux**](https://github.com/manaflow-ai/cmux) ★ 29.4k | [Stop queued Python stream reads cleanly after close](https://github.com/manaflow-ai/cmux/pull/21351) | Oct 2026 |
| [**retell-client-js-sdk**](https://github.com/RetellAI/retell-client-js-sdk) ★ 22 | [Prevent call takeover after the monitor disconnects](https://github.com/RetellAI/retell-client-js-sdk/pull/35) | Oct 2026 |
| [**composio**](https://github.com/ComposioHQ/composio) ★ 31.8k | [Fix Pydantic field aliases in Python tool execution](https://github.com/ComposioHQ/composio/pull/4907) | Oct 2026 |
| [**baml**](https://github.com/BoundaryML/baml) ★ 9.7k | [Teach initialize_runtime to handle trailing slashes](https://github.com/BoundaryML/baml/pull/5223) | Oct 2026 |
| [**cli**](https://github.com/fosrl/cli) ★ 80 | [Select ARMv6 binary on armv6l](https://github.com/fosrl/cli/pull/158) | Oct 2026 |
| [**txtai**](https://github.com/neuml/txtai) ★ 13.9k | [Preserve ordered-list start values in HTMLToMarkdown](https://github.com/neuml/txtai/pull/1356) | Oct 2026 |
| [**sentence-transformers**](https://github.com/huggingface/sentence-transformers) ★ 19.4k | [Rescore with the CrossEncoder when only min_score is set in mine_hard_negatives](https://github.com/huggingface/sentence-transformers/pull/4073) | Oct 2026 |
| [**txtai**](https://github.com/neuml/txtai) ★ 13.9k | [Skip NULL aggregate values from shards with no matching rows](https://github.com/neuml/txtai/pull/1331) | Oct 2026 |
| [**haystack**](https://github.com/deepset-ai/haystack) ★ 27.4k | [Treat None meta values as missing in MetaFieldRanker](https://github.com/deepset-ai/haystack/pull/12863) | Sep 2026 |
| [**opensre**](https://github.com/Tracer-Cloud/opensre) ★ 18.5k | [Improve RCA prompt for evidence-grounded diagnosis](https://github.com/Tracer-Cloud/opensre/pull/716) | Apr 2026 |
<!-- oss:end -->

---

## Engineering toolbox

**Languages:** Python, Go, TypeScript, JavaScript, SQL, Scala, C

**AI and agents:** PyTorch, Transformers, PydanticAI, CrewAI, LangGraph, LangChain, MCP, DSPy, RAG, Sentence Transformers, scikit-learn

**Backend and data:** FastAPI, Flask, Next.js, Postgres, SQLAlchemy, Drizzle, Pinecone, Pandas, NumPy, Spark

**Infrastructure:** Kubernetes, Docker, Prometheus, Cloudflare Workers, AWS, Azure, GitHub Actions, Linux

---

## Let's connect

I'm interested in teams building AI agents, evaluation and observability infrastructure, developer tools and full-stack ML products. Reach me at [gaurav.pvt25@gmail.com](mailto:gaurav.pvt25@gmail.com), on [LinkedIn](https://www.linkedin.com/in/gauravchintak/), or through my [portfolio](https://gauravch-code.github.io/Portfolio/).
