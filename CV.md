# Mohammad Mazloom

**AI Automation & Integration Specialist**

London, United Kingdom · Remote employment and contract opportunities

[GitHub portfolio](https://github.com/vanderAI) · [mo.mazloom@proton.me](mailto:mo.mazloom@proton.me)

## Professional profile

AI automation specialist with over one year of freelance experience and six paid projects delivered. I connect conversational AI with business applications and data services, taking requirements through system design, integration, testing and delivery. My focus is on workflows that handle incomplete inputs, repeated events and unexpected provider responses explicitly.

## Freelance experience

**AI Automation & Integration | Project-based work**

- Delivered client work across AI automation and integration, including conversational assistants, Telegram bots, RAG and workflow troubleshooting.
- Took end-to-end responsibility for selected projects, defining requirements, planning system components and directing AI-assisted implementation through delivery.
- Investigated workflow failures, chatbot behaviour and integration issues, then guided debugging and verification.

## Featured independent project

### [Identity-Safe Qualified Callback](https://github.com/vanderAI/vapi-voice-crm)

Independent project · Vapi, n8n, HubSpot, Redis

A voice-to-CRM system designed to capture qualified callback preferences while protecting existing contact data.

- Directed modular system design, prompt development, AI-assisted implementation, debugging and regression testing.
- Addressed repeat CRM processing by gating eligible final-call events and claiming the call ID using Redis `SET NX` with a seven-day expiry.
- Separated contact matching from permission to write names. The workflow omits both name fields when structured identity evidence is insufficient, allowing otherwise eligible follow-up to continue.
- Required exact CRM matching for the update path and an acknowledged contact write before associating the callback note. The review edition models the Langfuse decision-trace route with a mock sink.
- The portfolio edition includes a 24-node n8n workflow, JavaScript and an executable replay. **133 offline tests passed** across core, follow-up, replay, graph and network checks.
- Produced the demonstration with AI-assisted narration and a versioned media workflow.

[Architecture](https://github.com/vanderAI/vapi-voice-crm/blob/main/docs/ARCHITECTURE.md) · [Engineering decisions](https://github.com/vanderAI/vapi-voice-crm/blob/main/docs/ENGINEERING_DECISIONS.md) · [Testing](https://github.com/vanderAI/vapi-voice-crm/blob/main/docs/TESTING.md) · [Video demo](https://github.com/vanderAI/vapi-voice-crm#video-demonstration)

## Selected projects

**[Media Automation Lab](https://github.com/vanderAI/media-automation-lab)** · A Python review tool prepared with AI assistance. It checks frame ranges, exports SRT captions and verifies synthetic previews with FFmpeg and ffprobe. The example builds on lessons from an independent media pilot using Python, FFmpeg and Remotion. Five tests cover caption export, range checks and preview validation.

**[OmniQuant](https://github.com/vanderAI/omniquant)** · Historical architecture case study on routing market-research requests and scheduled jobs while retaining user preferences and journal state. Synthetic examples show how the workflow handles missing records and provider errors.

**[Automation Infrastructure](https://github.com/vanderAI/automation-infrastructure)** · Architecture case study on separating n8n workflow execution from PostgreSQL and Redis state, observability and platform management in a self-hosted Docker environment.

**Earlier Telegram research assistant** · A separate AI-assisted project combining LLM tools, market-data retrieval, chart generation and watchlist scanning.

**Earlier trading automation** · Experimented with cTrader automation, custom indicators and automated strategies, using historical backtesting and paper trading.

## Technical Competencies

- **AI & Automation** · Conversational AI, voice agents, RAG, LLM tool integration and n8n.
- **Integration & Reliability** · REST APIs, webhooks, CRM workflows, structured data validation, idempotency and offline regression testing.
- **Technical Ecosystem** · Vapi, HubSpot, Redis, PostgreSQL, Docker, Linux, Langfuse trace design, FFmpeg and Remotion.
- **Development Approach** · Modular system design, prompt and context engineering, and AI-assisted development.

## Languages

Persian (native) · English (intermediate)
