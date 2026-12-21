# Changelog

All notable changes to [leonardogarciar.com](https://leonardogarciar.com).

## 2026-12-21 — About

### Removed
- n8n from About, CMR GROUP experience and Achievements (ES/EN); kept under Skills (used for testing).

## 2026-12-19 — Hero headline

### Changed
- Hero subtitle now matches the LinkedIn headline; the separate technology line was merged into it.
- Hero text column constrained so the photo stays beside the text on desktop; CSS version bumped.

## 2026-12-19 — Skills

### Added
- Desk365 under Ticketing & ITSM (ES/EN).
- CMR GROUP experience: Desk365 implementation as the IT service desk platform.

### Changed
- Backup & Storage: HP StorageEasy and Synology NAS listed separately.
- "HP" renamed to "Hewlett Packard Enterprise" (skills and CMR experience).
- Irish flag next to the location in About and Contact.

### Removed
- CMR GROUP: vendor coordination bullet (Microsoft, Telefónica).

## 2026-12-19 — LinkedIn URL

### Changed
- LinkedIn links (hero, contact, JSON-LD) moved to `linkedin.com/in/leonardogarciareano`.

## 2026-12-19 — Automation portfolio

### Added
- **Infra Automation Toolkit** as the first Key Project (ES/EN), linking to the public GitHub repository: Password Expiry Notifier (Microsoft Graph, FGPP, RBAC for Applications, gMSA), 34 Pester tests, CI on Windows and Linux.
- **GitHub** button in the hero and GitHub link in Contact.
- CMR GROUP experience: password-expiry notification service, RDS/VDI platform with Dell Wyse thin clients, ESXi 7.0 U3 patching across Barcelona and Madrid, Cisco core with LACP/PAgP and Python (Netmiko) automation, SQL Server inventory and file-server migration sizing.
- Skills: Microsoft Graph API, RDS / VDI, Cisco IOS, Pester, Python (Netmiko), GitHub Actions.
- JSON-LD: repository in `sameAs`, new `knowsAbout` entries.

### Changed
- Styles for inline `code`; CSS cache-busting version bumped.

## 2026-12-18 — Experience

### Removed
- Freelance IT Consultant entry from Professional Experience (ES and EN).

### Changed
- CV PDF replaced with the original Word CV: CMR Group dates set to May 2023 – March 2026; phone number and "Immediate availability" removed.

## 2026-12-09 — RACK view

### Added
- **WEB / RACK switch** in the navbar, styled as a rocker power switch (O / I). WEB is the default view; the visitor's choice is remembered in `localStorage`.
- **RACK view**: the same content rendered as a network cabinet. Each section is a rack-mounted device with ears, screws, handles and U numbers, mounted on the rails:
  - U1 Main controller (hero) · U2 Patch panel (About) · U3 Firewall (Experience)
  - U4 Load balancer (Achievements) · U5 Server (Projects) · U6 Disk enclosure (Skills, one drive sled per category)
  - U7 Tape library (Education) · U8 UPS (Contact) · U9 PDU · U10 Fan tray
- **Switch touchscreen** (UniFi-style) on the hero: rotating pages with the photo, live throughput chart and system stats. Throughput values are simulated.
- **UPS status display**: input/output voltage, load and battery bars, runtime and watts (simulated, updated every second).
- Datacenter aisle background, loaded only when RACK view is switched on.
- All rack styles live in `css/rack.css`, scoped under `html.rack`. Animations pause on hidden tabs and respect `prefers-reduced-motion`.

### Removed
- Side cabling and callout labels (visual clutter).

## 2026-12-09 — Content, CV and visual fixes

### Changed
- Work history updated: CMR Group May 2023 – Mar 2026, freelance role added, Aramark merged into one role, Telefónica and IPASME added.
- Homelab project rewritten with the real stack (Proxmox, OPNsense/VLANs, Twingate, K3s, ArgoCD, Harbor, Ansible, OpenTofu).
- New CV (`files/Leonardo_Garcia_Reano_CV.pdf`) matching the site.
- Hero with title and CV / LinkedIn / Portfolio buttons; About split into paragraphs; achievements 2×2; skills as chips.

### Fixed
- Contact links contrast, touch targets, mobile navbar overflow, anchors hidden behind the sticky header.
- Language CSS overriding grid layouts.

### Security / privacy
- Phone numbers removed from the site and the public CV.

## 2026-12-09 — Technical cleanup

### Added
- Meta description, canonical URL, Open Graph / Twitter cards, JSON-LD `Person`, favicon, README.

### Changed
- English is now the default language.
- Hero photo PNG (533 KB) → WebP + JPEG fallback (~26 / 40 KB).
- CSS links versioned (`?v=`) so browsers and Cloudflare load new styles after each release.

## 2026-07 — Initial version
- Static bilingual (ES/EN) portfolio uploaded to GitHub Pages.
