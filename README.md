# TysonIsham7

I build security tools, agent infrastructure, and small products. Most of the legwork is done by a team of AI agents, and I hold the approval gates.

## How I build

- **Grok Bot team.** I run several Grok Bots with separate jobs: chief of staff, ideas, research, and bookkeeping and ops for a short-term rental business. They hand work to each other through shared task boards. Nothing sends, ships, or merges without my yes.
- **Grok CLI.** I use fresh Grok CLI sessions as independent testers. A session uses a new build the way a real user would, then writes a merge or no-merge verdict before I review the PR.
- Every repo follows the same rules: PRs only, no secrets or machine details in commits, and a leak scan before anything private goes public.

## Featured

### [Vigil](https://github.com/TysonIsham7/vigil-public)
An early first-pass check for certificates, lookalike domains, and known advisories. A CLI, a Chrome extension, and a Safari/iOS container share one scan core. It also includes `vigil agent-guard`, a local proxy that shows what an AI agent actually sends out, and a page check that flags text trying to give an agent instructions. Build it yourself; it is not in any store.

### [Structured Web](https://github.com/TysonIsham7/structured-web)
A spec for a web where typed data and declared actions are the main representation and the human page is rendered from them. Agents call actions instead of scraping pages. It has three layers: language, library, and protocol. The language layer has a first implementation with a validator. Library and protocol are still specs.

### [Site kit demo](https://site-kit-tau.vercel.app)
A git-backed Next.js site where all content is JSON and Markdown in the repo, so an agent can edit it like a CMS with no dashboard. Swap the content folder and it becomes a different brand.

## Smaller tools

- [File Wheel](https://github.com/TysonIsham7/file-wheel-public): Mac menu-bar file converter. Drop a file on the wheel, pick a format.
- [usb-verify](https://github.com/TysonIsham7/usb-verify): offline CLI for preliminary USB checks on hardware wallets, Ledger first. Early.
- [agentic-iphone-use](https://github.com/TysonIsham7/agentic-iphone-use): a hardened fork of WebDriverAgent so an agent can drive an iPhone. Unofficial.

## Forks I maintain

- [TailRemote with expanded Mac functions](https://github.com/TysonIsham7/TailRemote-Expanded-Mac-Functions-Tyson-Mod): my modified build of [C4T4/TailRemote](https://github.com/C4T4/TailRemote) by Catalin, an iPhone client for macOS Screen Sharing over Tailscale. The app is his. I added Mac-side functions for my own use.
- [Upscayl, hardened](https://github.com/TysonIsham7/upscayl-hardened-stripped-electron-45-2-1): Upscayl with PostHog, Firebase, and Termbin removed, webSecurity on, and Electron 45.2.1. AGPL. Not affiliated with Upscayl.

## Research in progress (private for now)

- **Parity:** a small language where checking a proof is one linear compiler pass, aimed at authorization logic. A hosted demo is planned.
- **Watermark as authorization:** red-team rounds where forged text got past a gate that trusted a statistical AI-output watermark. Write-up coming.
- **Magnetoshell:** a concept, worked out with a collaborator, that uses a spacecraft's cryogenic propellant to cool a superconducting coil. The coil moves reentry drag into a plasma volume tens of meters from the ship. Write-up coming.
- A payroll-continuity proposal for a post-labor economy (book draft).

## Find me

- X: [@tysonisham](https://x.com/tysonisham)
