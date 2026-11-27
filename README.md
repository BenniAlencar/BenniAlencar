<div align="center">

<img src="assets/banner_header.png" width="100%" alt="Benni Alencar — Sovereign AI Infrastructure & Principal Systems Architecture"/>

<br/>

# BENNI ALENCAR
### Principal AI Systems Architect · Founder @ [Benni OS](https://benni-os.net)

<p align="center">
  <b>Sovereign Quad-Node Mesh · 30B–35B MoE Local Inference · Zero-Trust Agent Governance · Local 4K AI Cinema</b>
</p>

[![Website](https://img.shields.io/badge/Portal-benni--os.net-00F0FF?style=for-the-badge&logo=firefox-browser&logoColor=black)](https://benni-os.net)
[![DEV.to](https://img.shields.io/badge/DEV.to-47%2B_Articles-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/bennialencar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Benni_Alencar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/benni-alencar/)
[![Benni-OS Org](https://img.shields.io/badge/Org-Benni--OS-6E44FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Benni-OS)
[![Verified Tests](https://img.shields.io/badge/Core_Suite-1%2C170%2B_Tests_Green-00C853?style=for-the-badge&logo=pytest&logoColor=white)](#-verified-engineering-ledger)
[![MoE Local](https://img.shields.io/badge/BIE-30B--35B_MoE_on_8GB_GPU-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](#-flagship-systems--live-architecture)

</div>

---

## Engineering Thesis

> *"Frontier reasoning orchestrates. Deterministic systems execute. Every autonomous action must run under strict capability boundaries, zero RAM/VRAM waste, and cryptographic proof."*

I design and ship **sovereign AI infrastructure** across four layers: **Quad-Node agent execution meshes** (`Project Benjamin`, `Project Adam`, `Nemesis`, `Benni Master OS`), **high-throughput local MoE inference** (`Benni Inference Engine` running 30B–35B models on 8–16 GB GPUs with zero RAM spill), **Zero-Trust governance & evals for Claude Code**, and **local 4K `Rec.709` / `120fps` video synthesis engines** (`H3-Apex Studio`, `YTMOS`).

---

## Flagship Systems — Live Architecture

<table>
  <tr>
    <td width="50%" align="center">
      <b>Project Benjamin</b><br/>
      <sub>Quad-Node Mesh · Zero-Token I/O Offloading · FastMCP 1.30.0 · CloudEvents v9.3 · HMAC-SHA256 · Stripe + Redis · <b>651/651 Tests</b></sub><br/><br/>
      <img src="assets/benjamin_demo.gif" width="100%" alt="Project Benjamin Quad-Node Mesh Demo"/>
    </td>
    <td width="50%" align="center">
      <b>Benni Inference Engine (BIE)</b><br/>
      <sub>30B–35B MoE Local Inference on 8–16 GB GPUs · 32K+ Context · Zero RAM Spill · OpenAI Drop-In · <b>166/166 Tests</b></sub><br/><br/>
      <img src="assets/bie_demo.gif" width="100%" alt="Benni Inference Engine 30B-35B MoE Demo"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Project Adam</b><br/>
      <sub>Local-First Autonomous Runtime · Revenue, Content, Browser & Agents · FastAPI + SQLite + Ollama + Approval Gate · <b>83/83 Tests</b></sub><br/><br/>
      <img src="assets/adam_demo.gif" width="100%" alt="Project Adam Local-First Runtime Demo"/>
    </td>
    <td width="50%" align="center">
      <b>H3-Apex Studio v2.5 RC & YTMOS 120fps</b><br/>
      <sub>4K 10-bit <code>Rec.709</code> on 8–40 GB+ GPUs · Web NLE · Multi-Engine · <code>120fps</code> NVENC + 48 kHz Foley · <b>155/155 Tests</b></sub><br/><br/>
      <img src="assets/amazon_griffin_4k.gif" width="100%" alt="H3-Apex Studio 4K Cinema Showcase"/>
    </td>
  </tr>
</table>

---

## Sovereign Quad-Mesh Topology

```mermaid
flowchart TB
    subgraph Control["1. Sovereign Control Plane & Inference"]
        BRAIN["Benni Master OS v9.4<br/>43 Canonical Skills · Reality Lock"]
        BIE["Benni Inference Engine (BIE)<br/>30B–35B MoE · 32K+ Context · Zero RAM Spill"]
        NEXUS["benni-nexus + claude-code-router<br/>80/20 Local/Frontier FinOps Routing"]
        BRAIN <--> BIE
        BRAIN <--> NEXUS
    end

    subgraph Mesh["2. Quad-Node Execution Mesh & Security"]
        BEN["Project Benjamin<br/>FastMCP 1.30.0 · CloudEvents v9.3 · HMAC-SHA256"]
        ADAM["Project Adam<br/>Local-First Agency · SQLite · Approval Gate"]
        NEM["Nemesis Gateway + agent-cyber-sentinel<br/>Tier-0 Zero-Trust · PreToolUse 0.0046 ms P50"]
        NEXUS --> BEN
        BEN <--> ADAM
        BEN <--> NEM
    end

    subgraph Media["3. Local 4K Cinema & 120fps Production"]
        APEX["H3-Apex Studio v2.5 RC<br/>8GB–40GB+ Auto-Scaling · Web NLE · 4K Rec.709"]
        YTMOS["YTMOS & Benni Video Engine<br/>60/120fps NVENC · GeoJSON OSINT · Whisper -42ms"]
        ADAM --> APEX
        ADAM --> YTMOS
    end
```

---

## Verified Engineering Ledger

| Flagship System | Domain | Verified Architecture & Proof |
| :--- | :--- | :--- |
| **Project Benjamin** | Sovereign Quad-Node Execution | Zero-Token I/O Offloading, FastMCP 1.30.0, CloudEvents v9.3, HMAC-SHA256, Stripe + Redis · **`651/651` tests** |
| [**`benni-inference-engine`**](https://github.com/Benni-OS/benni-inference-engine) | Local MoE Inference | 30B–35B MoE models with 32K+ context & zero PCIe RAM spill on 8–16 GB GPUs · **`166/166` tests** |
| **Project Adam** | Local-First Agency Runtime | FastAPI + SQLite + Ollama + FastMCP + Approval Gate for Revenue, Content & Browser ops · **`83/83` tests** |
| **H3-Apex Studio (v2.5 RC)** | Local 4K AI Cinema (Private) | `5,460.98 MB` peak VRAM on RTX 4060 8 GB · `2944×1280` 10-bit `Rec.709` · Web NLE · **`39/39` tests** |
| **Benni Video Engine & YTMOS** | 120fps Motion Studio (Private) | Code-driven OSINT GeoJSON, 3TR kinetic tracking, NVENC `120fps`, 48 kHz Foley (`-14 LUFS`) · **`116/116` tests** |
| [**`claude-code-sovereign`**](https://github.com/Benni-OS/claude-code-sovereign) | Zero-Trust `PreToolUse` Gate | `0.0046 ms` P50 policy scan · `6.54 ms` SQLite WAL + SHA-256 ledger · **`27/27` tests** |
| [**`claude-code-swarm`**](https://github.com/Benni-OS/claude-code-swarm) | Multi-Agent File Lock Arbiter | Deterministic ownership locks & merge arbitration for parallel Claude Code workers · **`30/30` tests** |
| [**`claude-code-eval`**](https://github.com/Benni-OS/claude-code-eval) | CI/CD Agent Eval Harness | AST symbol drift detection + prompt-injection red-teaming fuzzer · **`25/25` tests** |
| [**`claude-code-router`**](https://github.com/Benni-OS/claude-code-router) | 80/20 FinOps Router | Local/cloud model wire protocol & cost governance · **`33/33` tests** |

---

## Core Open-Source Ecosystem

- **Agent & Claude Code Suite ([`Benni-OS`](https://github.com/Benni-OS)):** `claude-code-sovereign`, `claude-code-swarm`, `claude-code-eval`, `claude-code-router`, `conductor-sdd`
- **MCP & Security Primitives ([`BenniAlencar`](https://github.com/BenniAlencar)):** `mcp-forge`, `agent-cyber-sentinel`, `reality-lock`, `benni-nexus`
- **Technical Deep-Dives:** [benni-os.net](https://benni-os.net) · [dev.to/bennialencar](https://dev.to/bennialencar) (47+ engineering articles) · [LinkedIn](https://www.linkedin.com/in/benni-alencar/)

<div align="center">
  <img src="assets/banner_footer.png" width="100%" alt="Benni Alencar Footer"/>
</div>
