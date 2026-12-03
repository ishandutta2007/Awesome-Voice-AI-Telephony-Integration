<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Voice AI & Telephony Integration Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoCllor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followersiishandutta2007?label=Follow" /></a>
</p>

# 🎙️ Awesome-Voice-AI-Telephony-Integration

## 📞 Top Voice AI & Telephony Integration Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The Voice AI & Telephony Integration market (AI voice agents and programmable voice infrastructure) is valued at approximately **$2.5B–$2.75B in 2025** and is projected to reach **$3.5B+ in 2026** (within a broader Conversational AI market of ~$17.7B–$18.0B), growing at a **35%–39% CAGR**. The sector has a **hybrid market structure**: **concentrated** at the foundation and infrastructure layer (dominated by hyperscalers, major CPaaS providers like Twilio, and leading TTS/LLM vendors), but **highly fragmented and competitive** at the application and orchestration layer (where specialized startups like Vapi, Retell AI, and Bland AI compete alongside open-source alternatives).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Voice](https://www.oracle.com/)** | Enterprise voice capabilities within Oracle's CX and cloud communications stack; suited for organizations already invested in Oracle's customer experience ecosystem. | Pay-as-you-go OCI consumption (Universal Credits; quote-based for enterprise CX voice). | **30-day free trial** with **$300 in cloud credits** + **Always Free** tier (limited Ampere compute, Autonomous DB, 10 TB/mo egress). | **$57B+** annual revenue (Oracle Corp.) |
| **[Twilio](https://www.twilio.com/)** | Foundational programmable communications platform providing SIP trunking, phone numbers, TwiML, Media Streams, and ConversationRelay API for real-time voice AI. | **$0.0085/min** inbound & **$0.0140/min** outbound (US local); numbers from **$1.15/mo**; ConversationRelay from **~$0.07/min**. | Free trial account (no credit card required) with **~$15.50** in promotional starting credit; no permanent free voice tier. | **$5.07B** annual revenue |
| **[Genesys Cloud](https://www.genesys.com/)** | Enterprise contact center and communications platform with AI orchestration, predictive routing, and workforce engagement (full CCaaS suite). | **$75/user/mo** (CX 1, voice-only, billed annually); **$115/user/mo** (CX 2, omnichannel); **$155–$240/user/mo** (CX 3–4). | No self-serve free trial; **GCX Activate** evaluation tenant via sales (capped at **10 users**, restricted test call durations & bot allocations). | **~$3.0B** annual revenue (~$2.9B ARR) |
| **[RingCentral](https://www.ringcentral.com/)** | Unified communications platform with voice, video, and messaging; API access for integrations, though not a primary choice for custom voice AI agent pipelines. | **$20/user/mo** (RingEX Core, billed annually; $30/mo monthly); RingCX contact center from **$65/user/mo**. | **14-day free trial** on self-serve RingEX plans (typically limited to 1–5 users); no self-serve trial for RingCX. | **$2.52B** annual revenue (~$2.62B TTM) |
| **[Vonage](https://www.vonage.com/)** | Communications platform with programmable voice, SIP, and Vonage AI Studio for building conversational agents; supported by OpenRing and Dograh. | Pay-as-you-go per-second billing starting at **~$0.01538/min** global PSTN (**~$0.008/min** US domestic) + virtual number rental fee. | Free developer trial account (no credit card) with **promotional starting credit**; restricted to verified account phone numbers only. | **~$1.3B–$1.4B** annual revenue (acquired by Ericsson for $6.2B) |
| **[Five9](https://www.five9.com/)** | Cloud contact center platform with AI-powered agent assist, IVR, and voice analytics; strong in enterprise contact center deployments. | **$119/user/mo** (Digital bundle, no voice) or **$159/user/mo** (Core bundle with voice); typically 50-seat minimum. | No self-serve free tier or free trial; requires a **sales-led custom demo** and consultation. | **~$1.1B–$1.2B** annual revenue |
| **[Aircall](https://aircall.io/)** | Cloud phone system for sales and support teams; integrates with CRMs and helpdesks, but lacks programmable media stream access for real-time voice AI. | **$30/license/mo** (Essentials, billed annually; $40/mo monthly) with a **3-license minimum** ($90/mo entry). | **7-day free trial** available directly via website. | **$204M+** ARR (**$1B** valuation) |
| **[Vapi](https://vapi.ai/)** | Managed voice AI platform with modular orchestration and a Vapi-compatible API that OpenRing emulates. | **$0.05/min** base hosting fee + pass-through LLM/STT/TTS/telephony (**~$0.10–$0.30+/min** all-in); Core support **$29/mo**. | No time-bound trial; **$5 in free starting credits** on free $0/mo tier (4 concurrent calls, 1 phone number, 14-day retention). | **$500M** valuation (tens of millions ARR) |
| **[Bland AI](https://www.bland.ai/)** | Managed voice AI API with all-inclusive per-minute pricing; enterprise tier adds HIPAA and self-hosted deployment options. | **$0/mo** platform fee (Start plan) at **$0.14/min** connected talk time ($0.05/min transfer); Build plan **$299/mo** at **$0.12/min**. | Freemium **Start tier** (no credit card required) with initial trial credits/inbound number, **10 concurrent calls**, and **100 calls/day** cap. | **~$250M–$500M** est. valuation ($100M+ raised) |
| **[Retell AI](https://www.retellai.com/)** | Managed voice AI platform with component-based pricing; on-premise available only on Enterprise plans. | **$0.055/min** base voice infra (**~$0.11–$0.15+/min** all-in with TTS/LLM/telephony); phone numbers from **$2/mo**. | No time-bound trial; **$10 in free starting credits** in sandbox tier with **20 free concurrent call slots** and 10 knowledge bases. | **$100M+** ARR ($4.6M–$5.1M raised) |



## 💻 Open-Source GitHub Projects

- **[Pipecat](https://github.com/pipecat-ai/pipecat)** [![GitHub_Stars](https://img.shields.io/github/stars/pipecat-ai/pipecat?style=social&color=white)](https://github.com/pipecat-ai/pipecat/stargazers)  
  Open-source Python framework for building real-time voice and multimodal conversational agents. Supports WebRTC, WebSockets, Twilio, Daily, and dozens of STT/LLM/TTS providers with low-latency audio pipelines.

- **[LiveKit Agents](https://github.com/livekit/agents)** [![GitHub_Stars](https://img.shields.io/github/stars/livekit/agents?style=social&color=white)](https://github.com/livekit/agents/stargazers)  
  Framework for building real-time, server-side programmable voice and video AI agents on top of LiveKit's WebRTC infrastructure, with native SIP trunking and telephony integration.

- **[TEN Framework](https://github.com/TEN-framework/ten-framework)** [![GitHub_Stars](https://img.shields.io/github/stars/TEN-framework/ten-framework?style=social&color=white)](https://github.com/TEN-framework/ten-framework/stargazers)  
  Open-source framework for conversational voice AI agents featuring real-time RTC, modular C++/Go/Python extensions, and low-latency speech-to-speech orchestration.

- **[Dograh](https://github.com/dograh-hq/dograh)** [![GitHub_Stars](https://img.shields.io/github/stars/dograh-hq/dograh?style=social&color=white)](https://github.com/dograh-hq/dograh/stargazers)  
  BSD-2-Clause open-source Vapi/Retell alternative with a **visual drag-and-drop workflow builder**. One-command Docker setup, built-in auto-generated keys and LLM/TTS/STT stack for immediate testing, and bring-your-own-provider support for Twilio, Vonage, Telnyx, Plivo, Vobiz, Cloudonix, and Asterisk ARI. Maintained by YC alumni; optional telemetry can be disabled.

- **[Vocode](https://github.com/vocodedev/vocode-core)** [![GitHub_Stars](https://img.shields.io/github/stars/vocodedev/vocode-core?style=social&color=white)](https://github.com/vocodedev/vocode-core/stargazers)  
  Open-source Python library for building voice-based LLM agents that connect to phone calls (Twilio, Vonage), Zoom meetings, and local audio streams.

- **[AVA AI Voice Agent for Asterisk](https://github.com/hkjarral/ava-ai-voice-agent-for-asterisk)** [![GitHub_Stars](https://img.shields.io/github/stars/hkjarral/ava-ai-voice-agent-for-asterisk?style=social&color=white)](https://github.com/hkjarral/ava-ai-voice-agent-for-asterisk/stargazers)  
  Production-oriented AI voice agent that connects Asterisk (ARI + AudioSocket) to OpenAI Realtime, Deepgram Voice Agent, Google Live, or ElevenLabs. Configuration via YAML; documented production deployment guide covering scaling, security hardening, and Docker networking. Ships with `gpt-realtime` as the default model.

- **[ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** [![GitHub_Stars](https://img.shields.io/github/stars/rasonyang/ai-native-callcenter?style=social&color=white)](https://github.com/rasonyang/ai-native-callcenter/stargazers)  
  Self-hosted AI call center built on **FreeSWITCH** where the AI answers by default and transfers to human agents via `mod_callcenter` queues. Single Go binary plus PostgreSQL and FreeSWITCH; supports OpenAI, Grok, Qwen, Doubao, or a custom Realtime gateway. One CDR per conversation across bot and human phases.

- **[Bolna](https://github.com/bolna-ai/bolna)** [![GitHub_Stars](https://img.shields.io/github/stars/bolna-ai/bolna?style=social&color=white)](https://github.com/bolna-ai/bolna/stargazers)  
  Open-source conversational voice AI agent platform designed for end-to-end telephony workflows, supporting Twilio, Plivo, and custom SIP/WebSocket integrations.

- **[VoicEra](https://github.com/COSS-India/VoicEra)** [![GitHub_Stars](https://img.shields.io/github/stars/COSS-India/VoicEra?style=social&color=white)](https://github.com/COSS-India/VoicEra/stargazers)  
  Apache-2.0 licensed, self-hosted voice AI infrastructure explicitly designed for **digital public infrastructure and low-resource languages**. Provider-neutral architecture with Bhashini and AI4Bharat integrations for Indic languages; supports Vobiz and Plivo telephony, Docker deployment, and full data ownership.

- **[OpenRing](https://github.com/elifalanrocha/openring)** [![GitHub_Stars](https://img.shields.io/github/stars/elifalanrocha/openring?style=social&color=white)](https://github.com/elifalanrocha/openring/stargazers)  
  Self-hosted, MIT-licensed voice AI agent platform with a **Vapi-compatible API**—change the base URL and migrate existing Vapi configurations. No platform fees; you pay providers (Deepgram, OpenAI, Twilio, etc.) directly. Runs via `npx openring` or Docker, with a 100% local stack option (Whisper, Ollama, Kokoro). Supports Twilio, Telnyx, Plivo, Vonage, and any SIP trunk.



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



## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Voice-AI-Telephony-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Voice-AI-Telephony-Integration&type=date&legend=top-left)

## ☕ Support

Thank you for checking out **Awesome-Voice-AI-Telephony-Integration**! 🙏  
If you found this list helpful, please consider **starring ⭐**, **forking 🍴**, or **sharing 📢** this repository with others.

[![Buy Me A Coffee](https://img.shields.io/badge/Sponsor-%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=github-sponsors&logoColor=black)](https://github.com/sponsors/ishandutta2007)

---

**Made for developers, contact center engineers, and organizations evaluating voice AI deployment options with an emphasis on self-hosting and vendor neutrality.**  

Let's make voice AI and telephony integration more open, cost-predictable, and user-controlled. 🚀
