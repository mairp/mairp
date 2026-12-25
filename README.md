<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-dark.svg" alt="What I build. Agents, networks and the harnesses that run them." width="100%">
</picture>

<p align="center"><code>Open source</code> · <code>Self-hosted</code> · <code>Spec-driven with <a href="https://specstride.ai">Specstride</a></code></p>

Network, cloud and AI infrastructure architect in Abu Dhabi. I build agents that operate networks, a harness that keeps coding agents honest, and the local inference that runs them. Nothing is reported done until something other than the agent has checked it.

<sub><code>// 01 · networks</code></sub>

## Agentic network operations

```text
 intent ─▶ ┌────────┐  CRs  ┌─────────────┐ reconcile ┌────────┐
           │ agents │ ────▶ │ controllers │ ────────▶ │ fabric │
           └───▲────┘       └─────────────┘           └───┬────┘
               │              gNMI telemetry              │
               └──────────────────────────────────────────┘
```

- [agentic-netops](https://github.com/mairp/agentic-netops): agents turn plain-language intent into Kubernetes CRs, controllers reconcile them onto a live SONiC EVPN/VXLAN fabric, and gNMI telemetry closes the loop. A service counts as deployed only once the device confirms it.
- [agentic-netops-srl](https://github.com/mairp/agentic-netops-srl): the same design on Nokia SR Linux.
- Labs I built at Nokia, published under [srl-labs](https://github.com/srl-labs): [quantum-safe ANYsec](https://github.com/srl-labs/sros-anysec-lab), [ANYsec with MACsec](https://github.com/srl-labs/sros-anysec-macsec-lab) and [streaming telemetry](https://github.com/srl-labs/srl-sros-telemetry-lab).

<sub><code>// 02 · specstride</code></sub>

## Specstride: “done” that means done

An agent that grades its own work says "done" when it isn't. [Specstride](https://specstride.ai) takes a Spec Kit feature to done phase by phase, unattended: the engine runs the tests, then [a separate reviewer](https://specstride.ai/#judge) has to approve the real change. Each approved phase is one commit with a signed record.

```text
          implement ─▶ verify ─▶ review ─▶ commit ─▶ next phase
```

| Repository | What it is |
|---|---|
| [specstride-core](https://github.com/mairp/specstride-core) | The engine and the `specstride` CLI |
| [specstride-plugin](https://github.com/mairp/specstride-plugin) | The Claude Code host |
| [specstride-dsh](https://github.com/mairp/specstride-dsh) · [specstride-hermes](https://github.com/mairp/specstride-hermes) | The dsh and Hermes hosts |
| [specstride-example](https://github.com/mairp/specstride-example) | Try it in five minutes on a three-phase feature |
| [mixture-of-loops](https://github.com/mairp/mixture-of-loops) | Generates unattended Specstride pipelines from Spec Kit artifacts |

Install the Claude Code host with `curl -fsSL https://specstride.ai/install.sh | bash -s -- plugin` (it [builds the core CLI first](https://specstride.ai/install/), because nothing is on npm yet). Apache-2.0, Linux.

**Built with it.** The engine commits each approved phase itself, as `specstride: phase N approved`, so you can check the history: [agentic-netops](https://github.com/mairp/agentic-netops/search?q=%22phase%22+%22approved%22&type=commits), [agentic-netops-srl](https://github.com/mairp/agentic-netops-srl/search?q=%22phase%22+%22approved%22&type=commits), [specstride-core](https://github.com/mairp/specstride-core/search?q=%22phase%22+%22approved%22&type=commits) (built by the earlier [Python Specstride](https://github.com/mairp/specstride)), [specstride-dsh](https://github.com/mairp/specstride-dsh/search?q=%22phase%22+%22approved%22&type=commits) and [trustcircle](https://github.com/mairp/trustcircle/search?q=%22phase%22+%22approved%22&type=commits).

<sub><code>// 03 · agent infrastructure</code></sub>

## Running agents on your own hardware

- [agentic-ops-bench](https://github.com/mairp/agentic-ops-bench): a model-by-harness benchmark on real ops tasks. Local 30B-class models on one RTX 3090 against hosted frontier models.
- [agent-observability-stack](https://github.com/mairp/agent-observability-stack): self-hosted token, cost and trace telemetry for agent fleets: LiteLLM and OpenTelemetry into Prometheus, Loki, Tempo, Grafana and Arize Phoenix.
- [qmd-memory-stack](https://github.com/mairp/qmd-memory-stack) and [qmd-gateway](https://github.com/mairp/qmd-gateway): local GPU-accelerated RAG memory for coding agents, and a shared MCP memory gateway for a fleet.
- [claude-plugins](https://github.com/mairp/claude-plugins): my Claude Code plugin marketplace, including [antares-scan](https://github.com/mairp/antares-scan), a first-pass security triage with a local 1B model.
- [agent-skills](https://github.com/mairp/agent-skills): the skills my agents use every day for GPU, fleet and Proxmox operations, memory and spec curation.

<sub><code>// 04 · governance</code></sub>

## AI governance

- [trustcircle](https://github.com/mairp/trustcircle): an AI governance control plane. It keeps an inventory of AI assets, routes decisions to the people who hold the authority (no self-approval), and exports signed evidence an auditor can verify. Controls map to ISO/IEC 42001, the EU AI Act and NIST AI RMF; it reports readiness, never certification. [See it running](https://github.com/mairp/trustcircle#see-it-running).

<sub><code>// 05 · more</code></sub>

## Also here

- **Applied agents:** [video-to-deck](https://github.com/mairp/video-to-deck) (videos to slide decks with local Whisper and OCR), [kedin](https://github.com/mairp/kedin) (LinkedIn drafts, posted only after I approve) and [havan](https://github.com/mairp/havan) (flight deals); both are public demos with dummy data.
- **Physical AI:** [nb-robotic-ai-hk](https://github.com/mairp/nb-robotic-ai-hk), our team's NVIDIA × Nebius "Sim to Table" hackathon work (Berlin, October 2026), including the honest closed-loop result of 0 of 9.
- **Lab tooling:** [kind-cilium-hubble-cluster](https://github.com/mairp/kind-cilium-hubble-cluster), [gpu_rtx_3090](https://github.com/mairp/gpu_rtx_3090) and [certforge](https://github.com/mairp/certforge).
- **Sites:** [mairp.ai](https://github.com/mairp/mairp.ai) and [specstride.ai](https://github.com/mairp/specstride.ai), both Astro, the second also a reusable template.

---

<p align="center"><code><a href="https://mairp.ai">mairp.ai</a></code> · <code><a href="https://specstride.ai">specstride.ai</a></code> · <code><a href="https://www.linkedin.com/in/marlon-paz-62b02366/">LinkedIn</a></code></p>
