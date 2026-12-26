# SHOAL Naming, Audience, and Content Plan

Copied from the project's working notes in Notion on December 26, 2026, so this repository doesn't depend on Notion. Edit this file first; the Notion page is the replica.

Private host details from the notes are left out on purpose. Setup steps live in the [reef setup guide](reef-setup.md), and current readiness is in [program status](program-status.md).

## The thesis

Most people think local AI means buying expensive hardware and running everything on one machine. It doesn't. SHOAL is the pattern where one affordable box on the network, the reef, runs inference, and every device in the house or office, the fish, uses it through a browser or thin agent.

This is the pattern that made home media servers work: one server, every screen. The difference is that the server runs AI models instead of movie files.

## Naming lock (2026-06-07)

| Term | Meaning |
| --- | --- |
| SHOAL | Shared Home/Office AI, Locally |
| Reef | The inference server |
| Fish | Every client device that talks to it |
| Shoal | The network of fish moving together |
| Ocean | Cloud APIs, when you need to go deep |

The project began on 2026-06-06 as "OpenClaw on Windows: The Gateway Node Pattern". It was renamed the next day, when its scope grew past OpenClaw and Windows to any client system and any agent framework.

## Who it is for

- **Hobbyists:** a laptop and any second device with 16 GB or more of RAM can be a SHOAL.
- **Families:** everyone gets an assistant, conversations can stay in the house, and Open WebUI's roles and model permissions let parents choose what children can reach.
- **Small offices:** a few people share one box, and client work can be processed on hardware the office controls.

The stronger case is control, not cost: you choose where prompts are processed, the monthly spend is predictable, local work continues during an internet outage, and you own the hardware. The [privacy case](privacy-case.md) and [cost comparison](cost-comparison.md) hold the caveats and the sources.

## The gateway machine can be modest

A laptop that only runs the agent gateway needs far less than the machine that runs the models. The notes estimated that a low-cost laptop with 8 GB of RAM would do, because the expensive work happens on the reef. That is an estimate, not a tested minimum.

| Part | Reference setup | Budget alternative |
| --- | --- | --- |
| Gateway machine | ASUS Vivobook Pro 15 | A Windows 10 or 11 laptop with WSL2 support |
| Compute node | Mac Studio M4 Max | A used small desktop with 32 GB of RAM, or a Raspberry Pi 5 (8 GB) for tiny models |
| Channel | Discord | Discord, Telegram, or the command line |

## Where SHOAL sits

| Project | Concern |
| --- | --- |
| Mac Studio Local AI Workbench | Compute |
| Infusing a Soul | Persona |
| SHOAL | Pattern |
| Articles and posts | Content |

## Search and tag reference

- **Primary keywords** (title, H1, meta): home AI server, private AI server, local AI server, self-hosted AI, Ollama home server
- **Secondary keywords** (H2, body): shared AI server home network, Open WebUI multi user, local LLM server setup, private ChatGPT alternative, AI server small office
- **Meta description:** Build a private AI server for your home or small office. One box on the network, every device talks to it. No subscriptions. No cloud. Your data stays yours.
- **LinkedIn tags:** #LocalAI, #SelfHostedAI, #PrivateAI, #AIForSmallBusiness, #HomeAIServer

## Content angles

These are drafts for future articles. Recheck every price and legal claim before publishing.

1. **"Build a SHOAL: Your Private AI Server for Under $800."** The end-to-end guide.
2. **"The Plex of AI."** One box, every screen.
3. **"Why Your Law Firm Needs a Fish Tank."** ABA Formal Opinion 512, client confidentiality, and the case for keeping AI conversations off the cloud.
4. **"Six ChatGPT Seats vs. One Mac Mini."** The cost comparison, with honest caveats.
5. **"The Windows Home Server Microsoft Should Have Built."** The gap that home server products left behind.
