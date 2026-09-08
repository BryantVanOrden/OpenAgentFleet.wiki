# Quickstart

From zero to an agent driving its own desktop, on one machine with Docker.

## Prerequisites

- Docker with Compose (Docker Desktop is fine; Linux gets you KVM speed on the VM tier later)
- ~8 GB free RAM, ~15 GB disk for images
- A model to point it at — an [Ollama](https://ollama.com) box on your LAN is the
  $0.00 path; any OpenAI/Anthropic/Gemini key also works ([[Connecting-Models]])

## 1. Bring the stack up

```bash
git clone https://github.com/BryantVanOrden/OpenAgentFleet.git
cd OpenAgentFleet
make up
```

`make up` generates a `.env` with fresh secrets, builds the sandbox desktop
image, and starts the stack: orchestrator, console, Postgres, and the local
embedding sidecar. First build takes a few minutes.

## 2. Create your admin

Open **http://localhost:8081**. The first-run screen asks you to create the
first administrator account — there are no default credentials anywhere.

## 3. Connect a model

Console → **Engines** → add a provider. For a LAN Ollama:

- **Base URL**: `http://YOUR-OLLAMA-HOST:11434`
- **Model**: any installed vision-capable model (the agent loop looks at
  screenshots, so vision matters — e.g. a `*-vision` tag)

More providers and fallback chains: [[Connecting-Models]].

## 4. Talk to the fleet

The home screen is one chat with every agent. `/new fleet_manager Oaf` provisions
a bot from the chat; `/bots` lists who is up; then just say what you want done —
name a bot to address it, or name nobody and the running fleet divides the work.
`/help` lists every command. Long goals are fine: a bot keeps working across step
windows until it has seen the result work on screen, filing a progress alert at
each boundary you can cancel from.

## 4b. Or deploy a bot by hand and give it a goal

Console → **Fleet** → deploy a bot (pick an archetype, or a blank one). Its
desktop appears as a live stream when it's ready. Type a goal into **Assign
task** — e.g. *"Open Firefox and find today's #1 story on Hacker News"* — and
watch it work.

Two things worth trying in the first five minutes:

- **Click the live stream.** You're driving the agent's mouse and keyboard;
  let go and the agent carries on.
- **Turn shell access off** for a bot (bot settings). The agent is forced
  through the GUI, which is the honest demo of what the product does.

## 5. Verify the installation (optional but satisfying)

```bash
bash scripts/smoke.sh          # end-to-end: provision, perceive, act, stream
bash scripts/verify-features.sh # feature-by-feature checks
```

## Where next

- [[Python-SDK-and-fleetctl]] — script everything you just clicked
- [[The-QEMU-VM-Tier]] — boot a sandbox as a real virtual machine
- [[Egress-Policies]] — restrict what a bot can reach
- The phone app (`make mobile`, Flutter) — alerts and takeover from the couch
