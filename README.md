# Awesome-Voice-AI-Telephony-Integration

# Top Voice AI & Telephony Integration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Programmable Voice, Conversational AI & Self-Hosted Telephony Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Voice AI & Telephony Integration**. These tools connect large language models and speech processing to phone networks—enabling AI agents to answer calls, place outbound campaigns, transcribe conversations, and hand off to human agents.

**Examples** include Oracle Voice, Twilio, Vonage, Five9, Genesys Cloud, RingCentral, Aircall, Bland AI, Vapi, Retell AI, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a fast-maturing open-source ecosystem, though it is fragmented across layers. No single project replicates the full Vapi/Retell managed experience end-to-end, but several self-hosted alternatives now cover the core workflow: **OpenRing** offers a Vapi-compatible API with no platform fees, **Dograh** provides a visual workflow builder, **VoicEra** targets public-good and low-resource-language deployments, and **AVA** / **ai-native-callcenter** demonstrate production Asterisk and FreeSWITCH integrations. The trade-off versus SaaS is operational ownership—you manage the SIP trunk, model API keys, and uptime.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Voice](https://www.oracle.com/)**  
  Enterprise voice capabilities within Oracle's CX and cloud communications stack; suited for organizations already invested in Oracle's customer experience ecosystem. Pricing is quote-based and tied to Oracle platform licensing.

- **[Twilio](https://www.twilio.com/)**  
  The foundational programmable communications platform, providing SIP trunking, phone numbers, TwiML, Media Streams, and the ConversationRelay API for real-time voice AI. Most open-source voice AI projects integrate Twilio as a telephony provider .

- **[Vonage](https://www.vonage.com/)**  
  Communications platform with programmable voice, SIP, and the Vonage AI Studio for building conversational agents. Also supported as a telephony provider by OpenRing and Dograh .

- **[Five9](https://www.five9.com/)**  
  Cloud contact center platform with AI-powered agent assist, IVR, and voice analytics; strong in enterprise contact center deployments rather than DIY voice AI pipelines.

- **[Genesys Cloud](https://www.genesys.com/)**  
  Enterprise contact center and communications platform with AI orchestration, predictive routing, and workforce engagement; a full CCaaS suite rather than a programmable voice API.

- **[RingCentral](https://www.ringcentral.com/)**  
  Unified communications platform with voice, video, and messaging; API access for integrations but not a primary choice for custom voice AI agent pipelines.

- **[Aircall](https://aircall.io/)**  
  Cloud phone system for sales and support teams; integrates with CRMs and helpdesks but does not provide the programmable media stream access needed for real-time voice AI agents.

- **[Bland AI](https://www.bland.ai/)**  
  Managed voice AI API with all-inclusive per-minute pricing; enterprise tier adds HIPAA and self-hosted deployment options. Concurrency limits scale from 10 (Start) to 100 (Scale) .

- **[Vapi](https://vapi.ai/)**  
  Managed voice AI platform charging ~$0.05/minute with a Vapi-compatible API that OpenRing emulates. Limited to 4 concurrent calls on base plans, with additional lines at $10/month per line .

- **[Retell AI](https://www.retellai.com/)**  
  Managed voice AI platform at ~$0.055/minute; 20 concurrent calls included, with additional capacity at $8/call/month. On-premise available only on Enterprise plans .

## Open-Source GitHub Projects

- **[OpenRing](https://github.com/elifalanrocha/openring)**  
  Self-hosted, MIT-licensed voice AI agent platform with a **Vapi-compatible API**—change the base URL and migrate existing Vapi configurations. No platform fees; you pay providers (Deepgram, OpenAI, Twilio, etc.) directly. Runs via `npx openring` or Docker, with a 100% local stack option (Whisper, Ollama, Kokoro). Supports Twilio, Telnyx, Plivo, Vonage, and any SIP trunk .

- **[Dograh](https://github.com/dograh-hq/dograh)**  
  BSD-2-Clause open-source Vapi/Retell alternative with a **visual drag-and-drop workflow builder**. One-command Docker setup, built-in auto-generated keys and LLM/TTS/STT stack for immediate testing, and bring-your-own-provider support for Twilio, Vonage, Telnyx, Plivo, Vobiz, Cloudonix, and Asterisk ARI. Maintained by YC alumni; optional telemetry can be disabled .

- **[VoicEra](https://github.com/COSS-India/VoicEra)**  
  Apache-2.0 licensed, self-hosted voice AI infrastructure explicitly designed for **digital public infrastructure and low-resource languages**. Provider-neutral architecture with Bhashini and AI4Bharat integrations for Indic languages; supports Vobiz and Plivo telephony, Docker deployment, and full data ownership .

- **[AVA AI Voice Agent for Asterisk](https://github.com/hkjarral/ava-ai-voice-agent-for-asterisk)**  
  Production-oriented AI voice agent that connects Asterisk (ARI + AudioSocket) to OpenAI Realtime, Deepgram Voice Agent, Google Live, or ElevenLabs. Configuration via YAML; documented production deployment guide covering scaling, security hardening, and Docker networking. Ships with `gpt-realtime` as the default model .

- **[ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)**  
  Self-hosted AI call center built on **FreeSWITCH** where the AI answers by default and transfers to human agents via `mod_callcenter` queues. Single Go binary plus PostgreSQL and FreeSWITCH; supports OpenAI, Grok, Qwen, Doubao, or a custom Realtime gateway. One CDR per conversation across bot and human phases .

- **[Vexyl AI Voice Gateway](https://github.com/vexyl-ai/vexyl-AI-voice-gateway)**  
  Docker-deployable middleware between Asterisk/FreeSWITCH/SIP and AI services (OpenAI, Gemini, Sarvam, Deepgram). Features sub-200ms latency, barge-in support, TTS caching, Redis-backed session management, and Prometheus metrics .

- **[Voice Noob](https://github.com/KenKaiii/voice-noob)**  
  Open-source voice agent platform with multi-LLM tiers (OpenAI, Google, Cerebras), 30+ CRM/calendar/e-commerce integrations, and an embeddable website widget. Positioned as a simpler Vapi alternative with transparent per-minute cost breakdowns and self-hostable Docker setup .

### Additional Strong Open-Source Options

- **Pipecat** — Open-source Python framework for assembling voice AI pipelines (STT + LLM + TTS + transport). Maximum control but maximum responsibility; you own compliance and debugging .
- **LiveKit Agents** — Framework for real-time voice agents with WebRTC transport and SIP bridging via community packages like `agent-transport` and `livekit-piopiy` .
- **Asterisk / FreeSWITCH** — The open-source PBX and softswitch foundations underlying AVA, ai-native-callcenter, and Vexyl. Asterisk is a programmable PBX; FreeSWITCH is a media-heavy softswitch .

**Frameworks for building custom systems**: For a **Vapi-compatible drop-in**, **OpenRing** offers the least migration friction. For a **visual workflow builder** with minimal setup, **Dograh** is the strongest self-hosted option. For **Asterisk-based deployments**, **AVA** provides a production-oriented integration with OpenAI Realtime. For **FreeSWITCH-based call centers** with human handoff, **ai-native-callcenter** demonstrates the pattern. For **public-good or Indic-language deployments**, **VoicEra** is purpose-built. Underlying all of these, **Pipecat** or **LiveKit Agents** provide the pipeline orchestration layer if you need to build custom.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Scope note**: This list spans multiple layers—managed voice AI platforms (Vapi, Retell, Bland), programmable telephony (Twilio, Vonage), contact center suites (Five9, Genesys), and self-hosted voice AI stacks (OpenRing, Dograh, VoicEra, AVA). These are not direct substitutes; a managed platform bundles telephony, models, and orchestration, while self-hosted stacks require you to assemble each layer.
- Self-hosted voice AI requires you to manage SIP trunks, model API keys, uptime, and compliance (HIPAA, call recording consent laws). "No platform fee" does not mean "no cost"—you still pay providers directly .
- Open-source licenses vary: **OpenRing** is MIT , **Dograh** is BSD-2-Clause , **VoicEra** is Apache-2.0 , and **AVA** / **ai-native-callcenter** licenses should be verified on their repositories.
- Concurrency limits on managed platforms (Vapi: 4 calls, Retell: 20 calls) can be a significant cost driver at scale; self-hosted stacks have no artificial limits but are bounded by your infrastructure .

---

**Made for developers, contact center engineers, and organizations evaluating voice AI deployment options with an emphasis on self-hosting and vendor neutrality.**  
Let's make voice AI and telephony integration more open, cost-predictable, and user-controlled.
