# Awesome Cypherpunk [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of open-source digital self-defense tools, operational security guides, self-hosted sovereign infrastructure, OSINT toolkits, and freedom bandwidth resources maintained by the **[Cypherpunk Society](https://cypherpunksociety.org)** at Frontier Tower, San Francisco.

---

## Contents

- [1. Foundational Digital Hygiene (Start Here)](#1-foundational-digital-hygiene-start-here)
- [2. Surveillance Self-Defense & Threat Modeling](#2-surveillance-self-defense--threat-modeling)
- [3. Hardened Operating Systems & Endpoint Security](#3-hardened-operating-systems--endpoint-security)
- [4. Self-Hosting & Sovereign Cloud Replacements](#4-self-hosting--sovereign-cloud-replacements)
- [5. Encrypted & Decentralized Communications](#5-encrypted--decentralized-communications)
- [6. Freedom Bandwidth, Tor & Censorship Circumvention](#6-freedom-bandwidth-tor--censorship-circumvention)
- [7. Counter-Surveillance, Censorship Measurement & Cognitive Security](#7-counter-surveillance-censorship-measurement--cognitive-security)
- [8. Ad-Tech Surveillance, Fingerprinting & Computational Propaganda](#8-ad-tech-surveillance-fingerprinting--computational-propaganda)
- [9. Open-Source Intelligence (OSINT) & Public-Interest Data](#9-open-source-intelligence-osint--public-interest-data)
- [10. Wikipedia, Offline Knowledge Commons & Public-Interest Law](#10-wikipedia-offline-knowledge-commons--public-interest-law)
- [11. Aaron Swartz Open-Source Legacy Projects](#11-aaron-swartz-open-source-legacy-projects)
- [12. Classic Cypherpunk Texts & Archives](#12-classic-cypherpunk-texts--archives)

---

## 1. Foundational Digital Hygiene (Start Here)

- **[Andrej Karpathy's *Digital Hygiene*](https://karpathy.bearblog.dev/digital-hygiene/)** — Practical baseline checklist for everyday personal security: password managers, hardware FIDO2/U2F keys (`YubiKey`), DNS filtering (`NextDNS` / `Pi-hole`), `Signal`, `Brave`, virtual credit cards (`Privacy.com`), `Mullvad VPN`, application firewall monitoring (`Little Snitch`), full-disk encryption, work/personal device separation, and avoiding IoT telemetry.
- **[Privacy Guides](https://www.privacyguides.org/)** — Community-audited recommendations for privacy-respecting browsers, email providers, DNS resolvers, and mobile/desktop hardening (successor to PrivacyTools).
- **[Consumer Reports Security Planner](https://securityplanner.consumerreports.org/)** — Customized step-by-step action plans for securing phones, laptops, and accounts.

## 2. Surveillance Self-Defense & Threat Modeling

- **[EFF Surveillance Self-Defense (SSD)](https://ssd.eff.org/)** — The Electronic Frontier Foundation's flagship curriculum on threat modeling, encryption, border-crossing device hygiene, and protest OpSec.
- **[Access Now Digital Security Helpline](https://www.accessnow.org/help/)** — 24/7 rapid-response digital security assistance and training resources for civil society, journalists, and activists.
- **[Library Freedom Project](https://libraryfreedom.org/)** — Slide decks, zines, and train-the-trainer curricula for teaching privacy and Tor in public spaces.
- **[The Hitchhiker's Guide to Online Anonymity](https://anonymousplanet.org/)** — Deep technical handbook on compartmentalization, pseudonymous identities, and network-level operational security.
- **[Autodéfense Numérique (Paris)](https://guide.boum.org/)** — Classic French digital self-defense manual born out of Parisian hackerspaces and La Quadrature du Net workshops.

## 3. Hardened Operating Systems & Endpoint Security

- **[Tails OS](https://tails.net/)** — Amnesic live operating system booted from a verified USB stick that routes all traffic through Tor and, by default, writes nothing to the host machine's disk.
- **[Qubes OS](https://www.qubes-os.org/)** — "A reasonably secure operating system" using Xen-based virtualization to compartmentalize work, personal, Whonix/Tor, and untrusted disposable VMs.
- **[GrapheneOS](https://grapheneos.org/)** — Hardened, privacy- and security-focused mobile OS for Pixel devices with sandboxed Google Play, per-app network toggles, and exploit mitigations.
- **[Whonix](https://www.whonix.org/)** — Two-VM anonymity OS architecture (Gateway + Workstation) that prevents IP/DNS leaks even if the workstation is compromised.
- **[Objective-See (macOS Open-Source Security)](https://objective-see.org/tools.html)** — Patrick Wardle's free, open-source macOS security suite:
  - **[LuLu](https://objective-see.org/products/lulu.html)** — Open-source macOS outbound firewall (free alternative to Little Snitch).
  - **[OverSight](https://objective-see.org/products/oversight.html)** — Alerts whenever the internal microphone or webcam is activated.
  - **[KnockKnock](https://objective-see.org/products/knockknock.html)** & **[BlockBlock](https://objective-see.org/products/blockblock.html)** — Persistence detection and monitoring.
- **[OpenSnitch](https://github.com/evilsocket/opensnitch)** — GNU/Linux interactive application firewall inspired by Little Snitch.

## 4. Self-Hosting & Sovereign Cloud Replacements

*Open-source, self-hostable alternatives to the commercial cloud stack:*

- **[Awesome-Selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted)** & **[selfh.st](https://selfh.st/)** — Comprehensive directories of software you can host on your own hardware or VPS.
- **Passwords & Keys:**
  - **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** — Lightweight, Rust-based self-hosted Bitwarden server.
  - **[KeePassXC](https://keepassxc.org/)** — Offline, cross-platform password manager with YubiKey challenge-response support.
- **DNS & Network Filtering:**
  - **[Pi-hole](https://pi-hole.net/)** & **[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)** — Self-hosted network-wide DNS sinkholes (pair with **[Unbound](https://nlnetlabs.nl/projects/unbound/about/)** for recursive DNS resolution).
  - **[NextDNS](https://nextdns.io/)** — Managed encrypted DNS firewall for mobile/roaming devices.
- **Mesh VPN & Zero-Trust Networking:**
  - **[WireGuard](https://www.wireguard.com/)** — Fast, modern kernel-level VPN tunnel.
  - **[Headscale](https://github.com/juanfont/headscale)** — Open-source, self-hosted implementation of the Tailscale control server.
  - **[Mullvad VPN](https://mullvad.net/)** — Account-number-only VPN accepting cash and Monero, with audited RAM-only WireGuard servers.
- **Files, Collaboration & Photos:**
  - **[Syncthing](https://syncthing.net/)** — Continuous, decentralized peer-to-peer file synchronization with no central server.
  - **[CryptPad](https://cryptpad.org/)** — End-to-end encrypted, zero-knowledge collaborative docs, sheets, and kanban boards.
  - **[Nextcloud](https://nextcloud.com/)** — Self-hosted file suite, calendar (`CalDAV`), and contacts (`CardDAV`).
  - **[Immich](https://immich.app/)** — High-performance self-hosted photo and video backup (on-device ML search).
- **Local AI (Zero Cloud Telemetry):**
  - **[llama.cpp](https://github.com/ggml-org/llama.cpp)** & **[Ollama](https://ollama.com/)** — Run open-weight LLMs and embeddings locally on Apple Silicon or Linux GPUs.

## 5. Encrypted & Decentralized Communications

- **[Signal](https://signal.org/)** — Gold-standard end-to-end encrypted messaging and calls (`Signal Protocol` / `PQXDH` post-quantum handshake).
- **[Matrix](https://matrix.org/)** & **[Element](https://element.io/)** — Open standard for federated, end-to-end encrypted (`Megolm`) real-time chat and Spaces (used by Fedora, Mozilla, Tor, and GrapheneOS; join [`#cypherpunksociety:matrix.org`](https://matrix.to/#/#cypherpunksociety:matrix.org)).
- **[Jitsi Meet](https://jitsi.org/)** — Open-source, WebRTC-based encrypted video conferencing (`meet.jit.si` or self-hosted).
- **[Briar](https://briarproject.org/)** & **[Cwtch](https://cwtch.im/)** — Peer-to-peer, metadata-resistant messaging routed over Tor Onion Services (Briar also syncs over Bluetooth/Wi-Fi mesh during internet blackouts).
- **[SimpleX Chat](https://simplex.chat/)** — Messaging network with zero user identifiers (not even random numbers), using unidirectional queues.
- **[OnionShare](https://onionshare.org/)** — Open-source tool to securely and anonymously share files, host static websites, and chat over Tor Onion Services directly from your laptop.
- **[Bluesky (AT Protocol)](https://bsky.app/)** & **[Mastodon (ActivityPub)](https://joinmastodon.org/)** — Open-protocol social networks with domain-based identity (`@cypherpunksociety.org`).

## 6. Freedom Bandwidth, Tor & Censorship Circumvention

- **[The Tor Project](https://www.torproject.org/)** — Anonymity network and onion routing ecosystem.
- **[Tor Snowflake](https://snowflake.torproject.org/)** — Ephemeral WebRTC browser/standalone proxy that lets anyone donate bandwidth to help censored users reach Tor safely from coworking or home Wi-Fi.
- **[Tor Relay Guide (`community.torproject.org/relay`)](https://community.torproject.org/relay/)** — Official runbooks for operating obfs4 Pluggable Transport bridges, middle/guard relays, and exit nodes.
- **[Emerald Onion](https://emeraldonion.org/)** — US West Coast 501(c)(3) non-profit transit provider and high-capacity Tor exit operator peering in the Bay Area (Fremont Cabal IX) and Seattle.
- **[Nos Oignons](https://nos-oignons.net/)** — French sister non-profit operating community-funded Tor exit nodes alongside **[La Quadrature du Net](https://www.laquadrature.net/)**.
- **[The Calyx Institute](https://calyxinstitute.org/)** — Non-profit privacy educator, Tor relay sponsor, and developer of CalyxOS.

## 7. Counter-Surveillance, Censorship Measurement & Cognitive Security

### The Citizen Lab, Amnesty Tech & Spyware Forensics
- **[The Citizen Lab (UofT Munk School)](https://citizenlab.ca/)** — Interdisciplinary laboratory investigating commercial spyware (Pegasus, Predator, Candiru), transnational repression, and network censorship ([Events & Seminars](https://munkschool.utoronto.ca/events) · [Citizen Lab Summer Institute](https://citizenlab.ca/summerinstitute/)).
- **[Citizen Lab Open-Source Repositories (`github.com/citizenlab`)](https://github.com/citizenlab):**
  - **[`citizenlab/test-lists`](https://github.com/citizenlab/test-lists)** — Community-curated URL testing lists for 200+ countries used by OONI and Censored Planet to detect website blocking.
  - **[`citizenlab/malware-indicators`](https://github.com/citizenlab/malware-indicators)** & **[`citizenlab/malware-signatures`](https://github.com/citizenlab/malware-signatures)** — Open-source YARA rules and IoCs from targeted spyware investigations.
  - **[`citizenlab/chat-censorship`](https://github.com/citizenlab/chat-censorship)** — Data and methodology for measuring automated keyword and image filtering in chat apps.
- **[Amnesty International Security Lab (`github.com/AmnestyTech`)](https://github.com/AmnestyTech)** — Co-investigators on the Pegasus Project; maintains **[`AmnestyTech/investigations`](https://github.com/AmnestyTech/investigations)** (spyware IoCs) and **[Mobile Verification Toolkit (`mvt-project/mvt`)](https://github.com/mvt-project/mvt)** to inspect iOS and Android backups for mercenary spyware traces.

### Global Network Censorship Measurement
- **[OONI — Open Observatory of Network Interference (`ooni.org`)](https://ooni.org/)** ([`github.com/ooni`](https://github.com/ooni)) — Spun out of the Tor Project; anyone can run the open-source **OONI Probe** app to test network blocking/throttling and publish real-time measurements to **[OONI Explorer (`explorer.ooni.org`)](https://explorer.ooni.org/)**.
- **[Censored Planet (University of Michigan)](https://censoredplanet.org/)** — Global remote measurement platform tracking DNS manipulation, TLS middleboxes, and national firewalls.

### Field Counter-Surveillance & Physical Security
- **[EFF Rayhunter](https://github.com/EFForg/rayhunter)** — Open-source Rust tool by EFF that runs on a $20 Orbic mobile hotspot to detect cell-site simulators (IMSI catchers / Stingrays) in the field.
- **[EFF Atlas of Surveillance](https://atlasofsurveillance.org/)** — Crowdsourced database documenting police surveillance tech (ALPRs, facial recognition, drones, Ring partnerships, real-time crime centers).
- **[DeFlock](https://deflock.me/)** — OpenStreetMap-powered community project mapping Automated License Plate Readers (ALPRs).
- **[Precursor / Betrusted (`betrusted.io`)](https://betrusted.io/)** — Bunnie Huang & Xobs's open-hardware, FPGA-verifiable RISC-V handheld device built for high-assurance cryptographic verification.

### Stanford Cyber Policy Center, SIO & Cognitive Security
- **[Stanford Cognitive Security Task Force](https://hai.stanford.edu/)** & **[Stanford Cyber Policy Center](https://cyber.fsi.stanford.edu/)** — Research on AI-driven persuasion, information integrity, cognitive resilience, and neural/BCI data privacy.
- **[Open-Source *Trust and Safety* Curriculum (`tsbook.org`)](https://tsbook.org/)** ([`TeachingTrustSafety` on GitHub](https://github.com/trust-safety-teaching-consortium/TeachingTrustSafety)) — Full open-source textbook, lecture slides, and bot-building labs developed from Stanford's *CS 152: Trust and Safety Engineering*.
- **[`stanfordio/skyfall`](https://github.com/stanfordio/skyfall)** — Open-source Bluesky AT Protocol firehose ingestion tool built at the Stanford Internet Observatory for studying decentralized social graphs in real time.
- **[Journal of Online Trust and Safety (`tsjournal.org`)](https://tsjournal.org/)** — Open-access peer-reviewed research on platform manipulation and information security.
- **[Chaos Computer Club (CCC) Media Archive (`media.ccc.de`)](https://media.ccc.de/)** — Decades of technical lectures on hardware hacking, cryptography, biometrics, and civic infrastructure from Chaos Communication Congress (every Dec 27–30 in Hamburg; 40C3 is 2026). Before each Congress, vote on the talks you want to see at the **[halfnarp (`halfnarp.events.ccc.de`)](https://halfnarp.events.ccc.de/)**, the CCC's open scheduling helper that turns audience picks into the Fahrplan.

## 8. Ad-Tech Surveillance, Fingerprinting & Computational Propaganda

*Tools and investigations exposing how browser/device fingerprinting, Real-Time Bidding (RTB) ad markets, and data brokers profile your digital ID and drive algorithmic feeds:*

- **[EFF Cover Your Tracks (`coveryourtracks.eff.org`)](https://coveryourtracks.eff.org/)** *(formerly Panopticlick)* — Live diagnostic tool testing how your browser's Canvas, WebGL, fonts, and hardware entropy create a unique tracking fingerprint even without cookies.
- **[Mullvad Browser](https://mullvad.net/en/browser)** & **[Tor Browser](https://www.torproject.org/download/)** — Browsers engineered with the Tor Project's anti-fingerprinting patches (`resistFingerprinting` / letterboxing) so every user shares an identical device profile.
- **[The Markup's *Blacklight* (`themarkup.org/blacklight`)](https://themarkup.org/blacklight)** ([`github.com/the-markup/blacklight-collector`](https://github.com/the-markup/blacklight-collector)) — Open-source real-time website privacy inspector (seeded by Craig Newmark Philanthropies) that scans any URL for canvas fingerprinters, session recorders, keyloggers, and ad-tech pixels.
- **[ICCL *Enforce* — Real-Time Bidding (RTB) & Data Broker Investigations](https://www.iccl.ie/digital-data/)** & **[Cracked Labs (*Corporate Surveillance in Everyday Life*)](https://crackedlabs.org/)** — Research by Dr. Johnny Ryan and Wolfie Christl exposing how RTB ad auctions broadcast user geolocation and behavioral profiles billions of times per day to data brokers, intelligence contractors, and micro-targeted political campaigns.
- **[Tracking Exposed (`tracking.exposed`)](https://tracking.exposed/)** & **[AlgorithmWatch](https://algorithmwatch.org/)** — Open-source tools and research auditing how recommendation algorithms personalize and fragment what different users see online.
- **[Oxford Computational Propaganda Project (COMPROP)](https://www.oii.ox.ac.uk/)** — Research on cyber troops, automated political manipulation, and micro-targeted influence operations.

## 9. Open-Source Intelligence (OSINT) & Public-Interest Data

### Bellingcat Open-Source Tools & Interactive Training
- **[Bellingcat Online Investigation Toolkit](https://bellingcat-toolkit.pages.dev/)** ([`github.com/bellingcat/toolkit`](https://github.com/bellingcat/toolkit)) — Searchable, community-maintained directory of satellite imagery, geolocation, maritime/aviation tracking, and social-media verification tools.
- **[Bellingcat Open Source Challenge (`challenge.bellingcat.com`)](https://challenge.bellingcat.com/)** — Free interactive CTF platform with 100+ hands-on geolocation, chronolocation, satellite, and maritime OSINT puzzles ideal for group workshops.
- **[Bellingcat Open-Source Research Notebooks](https://github.com/bellingcat/open-source-research-notebooks)** — Ready-to-run Jupyter / Google Colab notebooks teaching command-line and Python OSINT tools with zero local setup.
- **[Bellingcat Workshops (`bellingcat.com/workshops`)](https://www.bellingcat.com/workshops)** & **[Biweekly Thursday Discord Stage Talks](https://discord.gg/bellingcat)** — Live OSINT masterclasses and community walkthroughs.
- **Core Open-Source Repositories at [`github.com/bellingcat`](https://github.com/bellingcat):**
  - **[`auto-archiver`](https://github.com/bellingcat/auto-archiver)** — Automatically archive, hash, and screenshot social media posts, videos, and web pages from spreadsheets before they are taken down.
  - **[`osm-search`](https://osm-search.bellingcat.com/)** ([`github.com/bellingcat/osm-search`](https://github.com/bellingcat/osm-search)) — Visual proximity search over OpenStreetMap landmarks for photo/video geolocation without writing Overpass QL.
  - **[`ShadowFinder`](https://github.com/bellingcat/ShadowFinder)** — Calculates possible global coordinates of an image from object height, shadow length, and timestamp.
  - **[`sar-interference-tracker`](https://github.com/bellingcat/sar-interference-tracker)** — Google Earth Engine tool detecting military GPS/radar interference in Sentinel-1 SAR satellite imagery.
  - **[`wayback-google-analytics`](https://github.com/bellingcat/wayback-google-analytics)** — Links networks of websites by scraping historical Google Analytics IDs across the Wayback Machine.
  - **[`EDGAR`](https://github.com/bellingcat/EDGAR)** — Toolkit for investigating corporate and financial SEC filings.
  - **[`octosuite`](https://github.com/bellingcat/octosuite)** & **[`telegram-phone-number-checker`](https://github.com/bellingcat/telegram-phone-number-checker)** — CLI tools for GitHub and Telegram OSINT.
- **Third-Party Open-Source Tools Recommended by Bellingcat:**
  - **[QGIS](https://qgis.org/)** (open-source desktop GIS), **[Overpass Turbo](https://overpass-turbo.eu/)** (OSM query mining), **[ExifTool](https://exiftool.org/)**, **[InVID / WeVerify](https://www.invid-project.eu/tools-and-services/invid-verification-plugin/)** (video keyframe & reverse-image verification), **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**, **[ArchiveBox](https://archivebox.io/)**, and **[Whisper.cpp](https://github.com/ggml-org/whisper.cpp)**.

### Cross-Border, Legal OSINT & Public-Interest Databases
- **[UC Berkeley Human Rights Center Investigation Lab](https://humanrights.berkeley.edu/)** & **[The Berkeley Protocol on Digital Open Source Investigations](https://www.ohchr.org/en/publications/policy-and-methodological-publications/berkeley-protocol-digital-open-source)** — Co-published with the UN OHCHR; the global legal standard for verifying, chain-of-custody archiving, and presenting open-source digital evidence in court.
- **[Micah Lee's *Hacks, Leaks, and Revelations* (`hacksleaks.com`)](https://hacksleaks.com/)** — Free, open-access hands-on textbook teaching investigative data analysis with Python, SQL, Docker, and OCCRP Aleph on real leaked datasets.
- **[Distributed Denial of Secrets (`ddosecrets.com`)](https://ddosecrets.com/)** — Non-profit whistleblower and public-interest leak archive (501(c)(3)) indexing terabytes of searchable corporate and government datasets.
- **[MuckRock (`muckrock.com`)](https://www.muckrock.com/)** & **[DocumentCloud (`documentcloud.org`)](https://www.documentcloud.org/)** ([`github.com/MuckRock`](https://github.com/MuckRock)) — Open-source Freedom of Information Act (FOIA) request automation and collaborative document analysis suite.
- **[OCCRP Aleph](https://aleph.occrp.org/)** ([`github.com/alephdata/aleph`](https://github.com/alephdata/aleph)) — Open-source investigative data platform indexing company registries, leaked archives, sanctions lists, and court filings for cross-border journalism.
- **[ProPublica Open-Source & Data Tools](https://github.com/propublica)** —
  - **[Nonprofit Explorer & API](https://projects.propublica.org/nonprofits/)** — Searchable database of millions of IRS Form 990 filings.
  - **[`IRSx` (`990-xml-reader`)](https://github.com/propublica/990-xml-reader)** — Python library converting raw IRS 990 XML filings into structured JSON/objects.
  - **[ProPublica Events & Webinars](https://www.propublica.org/events)** — Walkthroughs of investigative methodologies and public datasets.

### Financial Transparency, Offshore Leaks & Beneficial Ownership

*The Offshore Leaks (2013), Swiss Leaks (2015), Panama Papers (2016, 11.5 million Mossack Fonseca documents), Paradise Papers (2017), FinCEN Files (2020), Pandora Papers (2021) and Suisse Secrets (2022) showed that financial secrecy is a small, reusable network of intermediaries rather than a set of hidden accounts: about 14,000 banks, law firms and formation agents sold Mossack Fonseca shells; a few professional nominees sat as director of thousands of companies; the layering stack is standard (BVI or Panama company, nominee officers, a trust or foundation, a Swiss, Luxembourg or Cyprus account, London, New York or Dubai property); and secrecy migrates onshore to South Dakota, Nevada and Delaware trusts when exchange-of-information rules tighten. The methods that cracked it, secure sourcing, document processing at scale, graph analysis and cross-referencing against public registries, are open source and the data is downloadable.*

- **[ICIJ Offshore Leaks Database (`offshoreleaks.icij.org`)](https://offshoreleaks.icij.org/)** ([downloads](https://offshoreleaks.icij.org/pages/database), [`github.com/ICIJ/offshoreleaks-data-packages`](https://github.com/ICIJ/offshoreleaks-data-packages)) — 810,000+ offshore entities, officers, intermediaries and addresses from every ICIJ leak, as CSV and a Neo4j dump; the standard clinic dataset for learning graph investigation.
- **[ICIJ Investigations](https://www.icij.org/investigations/)** — [Panama Papers](https://www.icij.org/investigations/panama-papers/), [Paradise Papers](https://www.icij.org/investigations/paradise-papers/), [FinCEN Files](https://www.icij.org/investigations/fincen-files/), [Pandora Papers](https://www.icij.org/investigations/pandora-papers/); each has a methodology write-up on how roughly 370 journalists in 76 countries shared one access-controlled corpus without copies leaving the system.
- **[ICIJ Datashare (`datashare.icij.org`)](https://datashare.icij.org/)** ([`github.com/ICIJ/datashare`](https://github.com/ICIJ/datashare)) — The open-source OCR (Tesseract), text-extraction (Apache Tika), named-entity and search platform ICIJ built for the leaks; runs on a laptop.
- **[Neo4j](https://neo4j.com/)** & **[Linkurious](https://linkurious.com/)** — The graph database and explorer used on the Panama Papers. Nodes are entities, officers, intermediaries and addresses; degree centrality finds nominee directors, shared addresses find clusters, shortest paths connect a politician to a company.
- **[FollowTheMoney (`followthemoney.tech`)](https://followthemoney.tech/)** — The entity schema behind [OCCRP Aleph](https://aleph.occrp.org/) (above) and OpenSanctions, for matching people and companies across leaks, registries and sanctions lists.
- **[OpenSanctions (`opensanctions.org`)](https://www.opensanctions.org/)** ([`github.com/opensanctions/opensanctions`](https://github.com/opensanctions/opensanctions)) — Open, continuously updated dataset of sanctioned entities, politically exposed persons and criminal watchlists with the `yente` matching API; takes data pull requests.
- **[OFAC Sanctioned Crypto Addresses (`xmrlist.com`)](https://xmrlist.com/tools/aml-check/sanctioned)** — The cryptocurrency addresses on the US Treasury SDN list, extracted per blockchain from the official data and refreshed daily, with a free address check.
- **[OpenCorporates (`opencorporates.com`)](https://opencorporates.com/)** — The largest open database of companies and officers, 200+ jurisdictions, free for public-interest use.
- **[Open Ownership (`openownership.org`)](https://www.openownership.org/)** & **[Beneficial Ownership Data Standard](https://standard.openownership.org/)** — The open data standard for who really owns a company, and the map of which countries publish registers.
- **Public registries used as ground truth:** [UK Companies House](https://find-and-update.company-information.service.gov.uk/) (persons-with-significant-control since 2016) and the [Register of Overseas Entities](https://www.gov.uk/guidance/register-an-overseas-entity) (2022), [NYC ACRIS](https://a836-acris.nyc.gov/) property deeds, [Equasis](https://www.equasis.org/) ship registry, the [FAA aircraft registry](https://registry.faa.gov/aircraftinquiry/), and [OpenLux](https://www.occrp.org/en/project/openlux) (OCCRP and Le Monde, 2021), which mapped Luxembourg's offshore sector from its public register without any leak. The US [FinCEN beneficial-ownership register](https://www.fincen.gov/boi) exempted domestic companies in March 2025, so US shells remain opaque.
- **Research on the structure of the network:**
  - **[Garcia-Bernardo, Fichtner, Takes & Heemskerk, *Uncovering Offshore Financial Centers: Conduits and Sinks in the Global Corporate Ownership Network* (Sci. Rep., 2017)](https://doi.org/10.1038/s41598-017-06322-9)** — Separates conduit jurisdictions (Netherlands, UK, Switzerland, Singapore, Ireland) from sinks (BVI, Cayman, Jersey, Bermuda) using the Orbis ownership graph.
  - **[Alstadsæter, Johannesen & Zucman, *Tax Evasion and Inequality* (AER, 2019)](https://doi.org/10.1257/aer.20172043)** — Matches Swiss Leaks and Panama Papers names to Scandinavian tax records; the top 0.01% evade about a quarter of their taxes.
  - **[EU Tax Observatory](https://taxobservatory.eu/)** & **[Atlas of the Offshore World](https://atlas-offshore-world.org/)** — Zucman's lab; country-level estimates of offshore wealth (about 8% of global household financial wealth) and real-estate holdings.
  - **[Tax Justice Network Financial Secrecy Index](https://fsi.taxjustice.net/)** — Ranks jurisdictions by secrecy score weighted by scale; the US has topped it since 2022.
- **Watchdogs that take volunteers and data:** [Global Witness](https://globalwitness.org/), [Global Financial Integrity](https://gfintegrity.org/), the [FACT Coalition](https://thefactcoalition.org/), [Transparency International US](https://us.transparency.org/), and the [Anti-Corruption Data Collective](https://acdatacollective.org/), which runs public-records projects on US real estate and trusts.
- **Source protection:** [SecureDrop](https://securedrop.org/) (Freedom of the Press Foundation, San Francisco; see section 11) and Signal. The Panama Papers source contacted Süddeutsche Zeitung over encrypted chat and insisted on it; the leak was only possible because the newsroom already had the tooling.

## 10. Wikipedia, Offline Knowledge Commons & Public-Interest Law

### Wikimedia & Offline Knowledge Infrastructure
- **[Wikipedia & The Wikimedia Foundation (`donate.wikimedia.org`)](https://donate.wikimedia.org/)** — San Francisco-based non-profit stewarding the open encyclopedia, **[Wikidata](https://www.wikidata.org/)** (CC0 structured knowledge graph used across OSINT), and **[Wikimedia Open Dumps (`dumps.wikimedia.org`)](https://dumps.wikimedia.org/)**; plaintiff in *[Wikimedia Foundation v. NSA](https://en.wikipedia.org/wiki/Wikimedia_Foundation_v._NSA)* challenging backbone mass surveillance.
- **[Kiwix (`kiwix.org`)](https://kiwix.org/)** & **[OpenZIM (`openzim.org`)](https://openzim.org/)** ([`github.com/kiwix`](https://github.com/kiwix)) — Open-source offline reader and `.zim` compression format that packs all of Wikipedia, Project Gutenberg, and Stack Exchange onto a single USB stick or Tails OS drive for censored or internet-blackout environments.
- **[Internet-in-a-Box (`internet-in-a-box.org`)](https://internet-in-a-box.org/)** — Turns a Raspberry Pi into an offline Wi-Fi library serving Wikipedia, OpenStreetMap, and open educational resources with zero internet connection.

### San Francisco & Bay Area Cyber Civil Defense & Legal Hubs
- **[UC Law SF (3 blocks from Frontier Tower — 200 McAllister St)](https://www.uclawsf.edu/):**
  - **[Center for Innovation (C4i) & Startup Legal Garage](https://www.uclawsf.edu/academics/centers/center-for-innovation/)** — Empirical research and legal clinics on platform accountability, open-source/privacy startups, and data governance.
  - **[LexLab & AI Law & Innovation Institute](https://www.uclawsf.edu/academics/centers/lexlab/)** — Hosts *Privacy Day* and bridges technologists and legal scholars on CCPA/CPRA, the California Delete Act (data-broker opt-out), and Fourth Amendment surveillance law.
- **[Craig Newmark Philanthropies — *Cyber Civil Defense* Initiative](https://craignewmarkphilanthropies.org/)** — San Francisco philanthropist Craig Newmark's $100M+ collective-defense ecosystem backing EFF, Wikimedia Foundation, ProPublica, The Markup (*Blacklight*), Bellingcat, Freedom of the Press Foundation (*SecureDrop*), and Consumer Reports (*Security Planner*).
- **[UC Berkeley CLTC *Citizen Clinic* (`cltc.berkeley.edu/program/citizen-clinic`)](https://cltc.berkeley.edu/program/citizen-clinic/)** & **[Consortium of Cybersecurity Clinics (`cyberclinics.org`)](https://cyberclinics.org/)** — Public-interest cybersecurity clinic at UC Berkeley training students to defend politically targeted nonprofits, independent media, and human rights defenders.

## 11. Aaron Swartz Open-Source Legacy Projects

*Active open-source projects founded or inspired by Aaron Swartz (`1986–2013`), featured at the annual November **[Aaron Swartz Day & International Hackathon](https://www.aaronswartzday.org/)** at the Internet Archive:*

- **[SecureDrop](https://securedrop.org/)** ([`github.com/freedomofpress/securedrop`](https://github.com/freedomofpress/securedrop)) — *Status: Active & Mature.* Originally coded by Aaron Swartz as *DeadDrop* with Kevin Poulsen and James Dolan; now maintained by the **[Freedom of the Press Foundation](https://freedom.press/)** and used by 70+ major newsrooms (including [ProPublica](https://www.propublica.org/tips/)). Includes **[SecureDrop Workstation](https://github.com/freedomofpress/securedrop-workstation)** built on Qubes OS.
- **[Open Library](https://openlibrary.org/)** ([`github.com/internetarchive/openlibrary`](https://github.com/internetarchive/openlibrary)) — *Status: Active.* Co-created by Aaron Swartz at the **[Internet Archive](https://archive.org/)** as an open, editable catalog for every book ever published (`AGPLv3`). Welcomes developer and data-librarian PRs year-round.
- **[`html2text`](https://github.com/Alir3z4/html2text)** (originally [`aaronsw/html2text`](https://github.com/aaronsw/html2text)) — *Status: Active.* Aaron's Python script converting HTML pages into clean Markdown text; now a foundational building block in modern open-source web-scraping and LLM pipelines.
- **[`web.py`](https://webpy.org/)** ([`github.com/webpy/webpy`](https://github.com/webpy/webpy)) — *Status: Maintained (Python 3).* Minimalist, anti-magic Python web framework created by Aaron Swartz.
- **[Tor2web](https://github.com/globaleaks/Tor2web)** — *Status: Maintained by GlobaLeaks/Hermes Center.* Co-created by Aaron Swartz and Virgil Griffith in 2008 to allow whistleblowers without Tor Browser to reach `.onion` dropboxes.
- **[Aaron Swartz Memorial Archive (`github.com/aaronsw`)](https://github.com/aaronsw)** & **[Raw Thought Blog Archive (`aaronsw.com/weblog`)](http://www.aaronsw.com/weblog/)** — Preserved code and essays.

## 12. Classic Cypherpunk Texts & Archives

- **[A Cypherpunk's Manifesto — Eric Hughes (March 9, 1993)](https://www.activism.net/cypherpunk/manifesto.html)** — *"Privacy is necessary for an open society in the electronic age... Cypherpunks write code."*
- **[The Crypto Anarchist Manifesto — Timothy C. May (1988/1992)](https://www.activism.net/cypherpunk/crypto-anarchy.html)**
- **[Why I Wrote PGP — Phil Zimmermann (1991)](https://www.philzimmermann.com/EN/essays/WhyIWrotePGP.html)**
- **[A Declaration of the Independence of Cyberspace — John Perry Barlow (1996)](https://www.eff.org/cyberspace-independence)**
- **[Guerilla Open Access Manifesto — Aaron Swartz (2008)](https://archive.org/details/GuerillaOpenAccessManifesto)**
- **[Cypherpunks Mailing List Archive (1992–1998)](https://cypherpunks.venona.com/)** — Historical archive of the original `cypherpunks@toad.com` list hosted by John Gilmore in San Francisco.

---

## Contributing

Contributions are welcome! Open a pull request or bring a tool to our monthly Cypherpunk Night clinic (doors 6:00 PM, clinic 6:30 PM / 18:30) at Frontier Tower, San Francisco.

## License

[MIT](LICENSE)
