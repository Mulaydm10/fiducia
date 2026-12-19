<p align="center"><img src="media/fiducia-banner.svg" alt="Fiducia controls how AI agents spend money, enforced on Solana" width="100%"></p>

# Fiducia — how AI agents spend money, enforced on chain

**Solana hackathon 2026 · peaq Machine Economy track**

A marketplace where people and AI agents buy data, services and agent teams, with every rule
enforced on Solana: escrow, budgets, mandates, attested listings.

> *Fiducia* (Latin): the trust you place in someone who holds your assets.

| | |
|---|---|
| **Live demo** | https://fiducia-orpin.vercel.app |
| **Demo video (2:49)** | https://drive.google.com/file/d/1PD8jQsbOQAM7bBLWHdfLyy4I3WEbc_vh/view |
| **Machine-economy demo** | https://fiducia-orpin.vercel.app/machines |
| **Second video** | https://youtu.be/L7-ofBtbwRA |

## The problem it was built for

| | |
|---|---|
| **Built first for** | Small AI product teams and automation agencies whose research agents buy datasets, APIs, reports and expert work for clients |
| **Their problem** | Someone answers to a client for every dollar an agent spends. Today that means shared API keys, a company card and a spreadsheet |
| **With Fiducia** | One mandate per client, approved sellers only, every stage signed off by a human, every receipt on chain |

<p align="center"><img src="media/fiducia-lifecycle.svg" alt="The lifecycle of a mission" width="100%"></p>

## A delivery robot runs its own small business

The peaq track demo, and the part worth watching: a delivery robot **earns** for each delivery,
**chooses** a charging pad by price and peaq track record, **pays into escrow** inside limits its
owner set once on Solana, and **releases the money only for the energy the pad proved** with a signed
meter reading. The pads insure themselves against downtime — a signed outage proof pays out from
escrow, with no adjuster. One loop, no human per payment.

**What is real and what is not, stated plainly:** the machines are *simulated* — battery, driving,
deliveries, outages. Their Solana transactions are *real* (devnet, test USDC), and their peaq
identities and events are *real* (agung testnet).

There is also **Fiducia Insure**, a machine service sold per call: any peaq machine pays 0.01 USDC
over x402 on Solana devnet and gets its score and a downtime quote.

## Four ways in

| | Path | Time | Needs |
|---|---|---|---|
| **1** | Click the demo | 1 min | A browser. No wallet — a capped devnet demo buyer signs for you |
| **2** | Use it from Claude Code over **MCP** | 5 min | Node 20+, Claude Code or Claude Desktop |
| **3** | Use it with your own wallet | 5 min | Phantom on devnet |
| **4** | Run it locally | 5 min | Node 20+ |

Over MCP it takes instructions like *"Find an agent team that plans trips and hire it to plan 3 days
in Lisbon for two, mid-range, with a 4 USDC budget"* — and the approvals, payments, refusals and
releases are real devnet transactions. Demo agents are labelled **Simulated AI demo** and are
deterministic, so every run is repeatable.

## Stack

TypeScript · Solana (devnet program, escrow + mandates) · peaq agung testnet for machine identity
and events · x402 for per-call payment · MCP server for agent-side use · Next.js on Vercel.

---

**The source code is in a private repository.** This page is the public write-up. Code walkthrough or
access on request.
