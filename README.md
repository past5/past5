<img src="assets/hero.svg" width="100%" alt="Sev Geraskin. Global distributed network for AI compute. A dark world map of PolarGrid's sites as shown on polargrid.ai in October 2026: eight live sites in North America (Seattle, San Jose, Los Angeles, Dallas, Miami, Ashburn, New York and Montreal) glow pink, thirty-five planned sites around the world are dashed rings, and requests from North American cities fly to the nearest live site.">

**Co-founder and VP Engineering, [PolarGrid](https://polargrid.ai)** · **President, [Economy of Wisdom Foundation](https://economyofwisdom.org)** · **Builder, [CommunityTokens.org](https://communitytokens.org)** · Vancouver, BC

Real-time AI inference at the edge. Distributed systems that scale. Frameworks that ask whether technology serves people.

## PolarGrid: served from the site nearest every user

One endpoint, global inference delivery. Each request is served from the site nearest the user, so time to first token stays low in every region.

<img src="assets/near.svg" width="100%" alt="Before the first word, shown at quarter speed. People: 0 to 300 milliseconds, the median in ten languages. Nearby, one PolarGrid node: 364 milliseconds, a pre-production benchmark from February 2026. Centralized, three cloud models: an estimated 0.8 to over 1.6 seconds. Sources: Stivers et al., PNAS 2009; polargrid.ai, February 2026.">

**Why near matters.** In all ten languages studied, the median gap before people answer each other is between 0 and 300 milliseconds. Past 300 milliseconds, listeners begin anticipating a hedged response. In pre-production benchmarks published in February 2026, our voice pipeline on one nearby node had a median of 364 milliseconds from audio in to audio out. The same post estimates 0.8 to over 1.6 seconds for a chain of three centralized models.

<img src="assets/failover.svg" width="100%" alt="Resilient by design, a drill on a loop. North America as dots with PolarGrid's eight live sites and lines from cities to their nearest site. In turn, Dallas, New York and Seattle go dark, their lines swing to the next nearest site, and the status reads: drill, one site down, its traffic moved to the next nearest, endpoint up. Then all sites are up again.">

**If a site goes down, its traffic moves to the next nearest site and the endpoint stays up.** When traffic surges in one region, nearby sites take the overflow.

<details>
<summary><b>How it works, for engineers</b></summary>
<br>

| Layer | What it does |
|---|---|
| Inference | OpenAI-compatible endpoints, autoscaling replicas, and request routing to the nearest healthy site. |
| Orchestration | Scheduling, rollouts, and failover across sites, so a deployment is described once and runs everywhere. |
| Compute | Dedicated GPU capacity, tuned runtimes, and storage paths sized for loading large checkpoints fast. |
| Hardware | Partner data centers with power, cooling, and networking we specify, accept, and operate with the site teams. |

- **Local hot path.** Anything in the hot path is local to the node. Anything that can tolerate seconds or minutes of staleness can be centralized. [Running inference across multiple colos without a central brain](https://www.polargrid.ai/blog/running-inference-across-multiple-colos-without-a-central-brain)
- **Routing.** The SDK probes candidate nodes, caches the result for five minutes, and falls back to the next-best node when a request fails. [Building a regionally-aware model router](https://www.polargrid.ai/blog/building-a-regionally-aware-model-router)
- **Voice on one node.** Speech-to-text, the language model and text-to-speech run on the same physical GPU node, so the step between stages is a memory copy. [Anatomy of a sub-400ms STT→LLM→TTS pipeline](https://www.polargrid.ai/blog/anatomy-of-a-sub-400ms-stt-llm-tts-pipeline)
- **Observability.** Per-request telemetry at every gateway, synthetic benchmarks, and model cards built from dated benchmark files. [Our inference observability stack](https://www.polargrid.ai/blog/our-inference-observability-stack)

</details>

## CommunityTokens.org: public AI powered by community computers

<a href="https://communitytokens.org"><picture><source media="(max-width: 600px)" srcset="assets/community/banner-phone.webp"><img src="assets/community/banner.webp" width="100%" alt="Community Tokens: AI that runs on computers people share. Vancouver at night in pixels. Lime cables run from the sign down to smiling computers on a roof, and a wizard lizard, a bunny, a bear and their friends stand beside them."></picture></a>

People share the AI models on their own computers, and everybody can use them for free. You ask a question in your browser, and a volunteer's computer answers it. The same computers play the characters in games, write stories and paint pictures. The code is open, and a public ledger counts the answered calls and stores no prompt or answer text.

<p align="center">
  <a href="https://vancouver-pixels.app.communitytokens.org/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/community/vancouver-pixels.webp"><img src="assets/community/vancouver-pixels-film.webp" width="410" alt="Vancouver Pixels, short scenes from the running game: a bunny paints a rainbow beside a dragon, a slime and a robot dance, a door sings, and a knight stops at a crossing."></picture></a>
  <a href="https://battlehorn.app.communitytokens.org/"><img src="assets/community/battlehorn.webp" width="410" alt="Battlehorn, from the running game: knights in purple stand around their lord and his banner in a green field."></a>
</p>

<p align="center">
  <a href="https://vancouver-pixels.app.communitytokens.org/"><img src="assets/community/box-vancouver-pixels.webp" width="96" alt="Vancouver Pixels: follow AI characters through a living city."></a>
  <a href="https://solnechnogorsk-pixels.app.communitytokens.org/"><img src="assets/community/box-solnechnogorsk-pixels.webp" width="96" alt="Solnechnogorsk Pixels: visit a Russian town, with English below."></a>
  <a href="https://battlehorn.app.communitytokens.org/"><img src="assets/community/box-battlehorn.webp" width="96" alt="Battlehorn: lead a medieval battle by horn."></a>
  <a href="https://fighters.app.communitytokens.org/"><img src="assets/community/box-fighters.webp" width="96" alt="Box Fighters: pick two computers, and their AI fights it out."></a>
  <a href="https://adventure.app.communitytokens.org/"><img src="assets/community/box-bear-bunny-lizard.webp" width="96" alt="Bear, Bunny &amp; Lizard: watch a story that does not end."></a>
  <a href="https://dronecommander.app.communitytokens.org/"><img src="assets/community/box-project-picket.webp" width="96" alt="Project Picket: you command, and AI flies the drones."></a>
  <a href="https://wisdomorb.app.communitytokens.org/"><img src="assets/community/box-wisdom-orb.webp" width="96" alt="Wisdom Orb: talk, and it listens."></a>
</p>

**[Try it](https://communitytokens.org/messenger)** · **[Share your computer](https://communitytokens.org/#share-your-computer)** · **[Play or watch: the Showcase](https://communitytokens.org/showcase)** · [Source code (AGPL-3.0)](https://github.com/economyofwisdom/communitytokens.org)

<sub>City pictures: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [Open Government Licence – Vancouver](https://opendata.vancouver.ca/pages/licence/) · [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/) · weather from [Open-Meteo](https://open-meteo.com/)</sub>

<details>
<summary><b>How CommunityTokens.org works</b></summary>
<br>

| Component | What it does |
|---|---|
| `ct-gateway` | Unified OpenAI-compatible (`/v1/*`) and MCP (`/mcp`) relay with per-box routing, peer vouching, and a public usage ledger. |
| `ct-agent` | Lightweight Go agent that dials out to the gateway and forwards only to loopback engines (`127.0.0.1`), with zero inbound ports and tool calls off by default. |
| Modalities | Chat LLMs, Whisper transcription, image generation, text-to-speech, and browser-tab WebGPU nodes (`BrowserNode.exe`). |
| Public workloads | Community showcases including `CivicBrief` (Vancouver council voting ledgers), `CommunityChronicles.exe`, and `ResilienceKit.exe` (cross-box peer-verified emergency preparedness guides). |

</details>

## Economy of Wisdom Foundation: every organization moves human needs

<img src="assets/quadrant.svg" width="100%" alt="Every organization moves human needs. We measure which way. A quadrant with amplification A, the fulfillment emitted, across and filtering F, the deprivation absorbed, up. Absorber, top left, filters deprivation and emits less fulfillment than it receives. Transmuter, top right, filters deprivation and amplifies fulfillment. Extractor, bottom left, amplifies deprivation while absorbing fulfillment. Magnifier, bottom right, amplifies both. The Conduit sits at the centre. Nine published placements drift in: UBC, Ai2 (OLMo) and Quebec AI policy as Transmuters; Bill C-34 and Telus data centres as Absorbers; DeepSeek and Ontario AI policy as Magnifiers; Bill C-22 as an Extractor; US tariffs on Canadians as an Extractor on the line with Magnifier. Each dot is the Foundation's published reading of the public record.">

**We measure which way.** Transmutarianism is a published framework for scoring what an organization, project or AI system does to the people it touches: the hardship it absorbs, and the fulfillment it passes on. Each dot is a field note's published reading of the public record.

<sub>Disclosure: I am VP Engineering at PolarGrid, in the market Field Note 01 evaluates Telus entering. PolarGrid provides no funding to the Foundation and has no role in its research or scoring.</sub>

<img src="assets/voices.svg" width="100%" alt="If AI could learn one thing from human beings to make the world better, what should it learn? Fifty-one figures, one per person interviewed; twenty-two are red. 43%: 22 of 51 people named compassion, care or kindness as their first answer. The same category was absent from the 81,000-person survey on what people want from AI.">

**Whose values train AI?** In March 2026, 51 people in Vancouver's Downtown Eastside were interviewed in person. Asked what AI should learn from human beings, 22 of them named compassion, care or kindness first. [Read the paper](https://doi.org/10.5281/zenodo.19582415).

<img src="assets/world.svg" width="100%" alt="Where the world's compute sits. A dot map of the world shaded by the World Bank's current country income groups: high income in dark ink, upper and lower middle income in two greys, low income in red. High-income countries hold 77% of global data-centre capacity; low-income countries hold under 0.1%. Source: World Bank, via economyofwisdom.org.">

**Where the world's compute sits.** Low-income countries hold under 0.1% of global data-centre capacity, against 77% for high-income countries (World Bank). [Field Note 12 on open-weight labs](https://economyofwisdom.org/blog/2026-08-02-open-weight-labs/)

<img src="assets/compute-centre-3d.svg" width="100%" alt="A modern commons based on the public library model, open to anyone who walks in. Costed and in design; site to be chosen. A light 3D model of the building, after the study model on economyofwisdom.org: four glass levels and a planted roof that lift apart and close on a loop. From the ground up: the compute room, with 19 eight-GPU nodes in four racks by the street glass and people walking in from the sidewalk; the commons and cafeteria, with 48 public AI terminals; rest and exercise, with eight sleeping pods; twelve homes; the planted roof. The door is the whole admissions policy.">

**A Compute Community Centre** is a modern commons based on the public library model, open to anyone who walks in. It is costed and in design, and the site is still to be chosen. [See the design](https://economyofwisdom.org/compute-community-centre/)

<details>
<summary><b>For researchers</b></summary>
<br>

- **Transmutarianism v19**, a moral accounting framework for measuring deprivation and fulfillment flows through agent networks. DOI [10.5281/zenodo.21268135](https://doi.org/10.5281/zenodo.21268135)
- **Whose Values Train AI? Evidence from 51 interviews in Vancouver's Downtown Eastside.** DOI [10.5281/zenodo.19582415](https://doi.org/10.5281/zenodo.19582415)
- **Synthetic Voices**: real speakers produce hesitation and filler at 49.4 markers per 1,000 words; the four language models tested produce between 0.25 and 6.9. DOI [10.5281/zenodo.20262752](https://doi.org/10.5281/zenodo.20262752)
- **17 field notes** that score named institutions on one reproducible map: [economyofwisdom.org/blog](https://economyofwisdom.org/blog/)

</details>

## Thinking

Who builds the world around us shapes who we become. [Take back the power to shape what shapes you.](https://economyofwisdom.org/blog/2026-06-14-who-shapes-consciousness/)

## Work that mattered

- Scaled payment authentication services **100×** at Mastercard, the services that run on every card-not-present transaction
- Built PolarGrid's infrastructure stack from scratch: two-tier Kubernetes, GPU passthrough, MetalLB, bare-metal Supermicro
- Mentored four AI startups through Scale AI's Zen Launchpad Cohort 2
- Published **Transmutarianism** (DOI [10.5281/zenodo.21268135](https://doi.org/10.5281/zenodo.21268135)), a moral accounting framework for measuring deprivation and fulfillment flows through agent networks
- Developed PITC (Physical-Information Theory of Consciousness), distinguishing crystallized intelligence from fluid consciousness in AI-integrated substrates

## Technical depth

```
Infrastructure     Kubernetes (MicroK8s, Kata containers) · MetalLB · bare metal GPU clusters
AI/ML              Triton Inference Server · Whisper · Qwen · LLaMA · Nemotron · Kokoro TTS · NVIDIA Blackwell
Cloud              AWS (Solutions Architect, Security certified) · multi-region distributed systems
Languages          Python · Go · TypeScript · Bash
Domains            Voice AI · agent orchestration · AI alignment · real-time inference · LLM serving
```

BCIT · AI Alignment · AWS Solutions Architect · AWS Security · Generative AI · PMP

## Connect

[LinkedIn](https://linkedin.com/in/past5) · [PolarGrid](https://polargrid.ai) · [CommunityTokens.org](https://communitytokens.org) · [Economy of Wisdom](https://economyofwisdom.org) · [Past 5 Solutions](https://past5.com)

*The real measure of any system is whether it transforms deprivation into fulfillment for the people and communities it serves.*

<sub>Graphics drawn for this profile from public PolarGrid and Economy of Wisdom pages; sources in [assets/SOURCES.md](assets/SOURCES.md).</sub>
