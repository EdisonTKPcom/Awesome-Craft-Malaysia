<div align="center">

# Awesome Craft Malaysia [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools useful to Malaysian SMEs, with verified MyInvois support called out separately.

![Tools](https://img.shields.io/badge/tools-21-6366f1?style=for-the-badge)
[![Categories](https://img.shields.io/badge/categories-5-0ea5e9?style=for-the-badge)](#contents)
[![Combined stars](https://img.shields.io/badge/combined_stars-175.0k-f59e0b?style=for-the-badge&logo=github)](#-leaderboard)
[![Stars](https://img.shields.io/github/stars/EdisonTKPcom/Awesome-Craft-Malaysia?style=for-the-badge&color=22c55e)](https://github.com/EdisonTKPcom/Awesome-Craft-Malaysia/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/EdisonTKPcom/Awesome-Craft-Malaysia?style=for-the-badge&color=ec4899)](https://github.com/EdisonTKPcom/Awesome-Craft-Malaysia/commits/main)

</div>

Official LHDN and IRBM documentation is a reference, not an open-source tool. Do not assume a generic ERP, POS or CRM is MyInvois-compliant or SST or EPF localized just because it is open source. For ERPNext, MyInvois support documented here is a separate Frappe app, not ERPNext core. For Odoo, official docs describe submission through Odoo registered as an intermediary on the taxpayer MyTax profile. This research did not find a clearly licensed, clearly maintained complete Malaysian statutory payroll package to list as verified.

## Contents

- [Dashboard](#dashboard)
- [Official references](#official-references)
- [Verified MyInvois integrations and SDKs](#verified-myinvois-integrations-and-sdks)
- [Verified Malaysia localization in Odoo](#verified-malaysia-localization-in-odoo)
- [Community documentation](#community-documentation)
- [Generic tools that need integration](#generic-tools-that-need-integration)
- [Related lists](#related-lists)
- [Star history](#star-history)


## Dashboard

<table>
<tr>
<td align="center"><h2>21</h2>listed projects</td>
<td align="center"><h2>5</h2>categories</td>
<td align="center"><h2>175.0k</h2>combined GitHub stars</td>
<td align="center"><h2>70.0k</h2>combined forks</td>
<td align="center"><h2>10/12</h2>pushed in the last 30 days</td>
<td align="center"><h2>5</h2>languages</td>
</tr>
</table>

**FACT** (snapshot taken 2026-11-15, GitHub API): 21 listed projects, 12 of them on GitHub with public repository statistics. Official documentation and other non-GitHub entries are listed but have no stars, forks or push dates.

**ESTIMATE**: 175.0k combined GitHub stars and 70.0k combined forks, summed from those API counts on the snapshot date. Live star badges next to GitHub entries may differ.

### 🏆 Leaderboard

<table>
<tr><th>Rank</th><th>Project</th><th>Kind</th><th align="right">Stars</th><th></th></tr>
<tr><td align="center">🥇</td><td><b>Odoo Community</b></td><td>ERP</td><td align="right">55.8k</td><td><code>████████████████████</code></td></tr>
<tr><td align="center">🥈</td><td><b>ERPNext</b></td><td>ERP</td><td align="right">41.3k</td><td><code>███████████████</code></td></tr>
<tr><td align="center">🥉</td><td><b>Chatwoot</b></td><td>Support inbox</td><td align="right">39.9k</td><td><code>██████████████</code></td></tr>
<tr><td align="center">4</td><td><b>Invoice Ninja</b></td><td>Invoicing</td><td align="right">10.6k</td><td><code>████</code></td></tr>
<tr><td align="center">5</td><td><b>Akaunting</b></td><td>Accounting</td><td align="right">10.3k</td><td><code>████</code></td></tr>
<tr><td align="center">6</td><td><b>Frappe HR</b></td><td>HR and payroll</td><td align="right">9.1k</td><td><code>███</code></td></tr>
<tr><td align="center">7</td><td><b>Dolibarr</b></td><td>ERP and CRM</td><td align="right">7.9k</td><td><code>███</code></td></tr>
<tr><td align="center">8</td><td><b>klsheng/myinvois-php-sdk</b></td><td>MyInvois SDK</td><td align="right">103</td><td><code>█</code></td></tr>
<tr><td align="center">9</td><td><b>ERPGulf MyInvois</b></td><td>ERPNext MyInvois app</td><td align="right">31</td><td><code>█</code></td></tr>
<tr><td align="center">10</td><td><b>syukranDev/e-invoice-sdk-nodejs</b></td><td>MyInvois SDK</td><td align="right">13</td><td><code>█</code></td></tr>
</table>


### Stars by category

```mermaid
pie showData
    title Combined GitHub stars by category
    "Official references" : 0
    "Verified MyInvois integrations and SDKs" : 147
    "Verified Malaysia localization in Odoo" : 0
    "Community documentation" : 10
    "Generic tools that need integration" : 174844
```

### Licences

![Custom](https://img.shields.io/badge/Custom-5-64748b?style=flat-square) ![MIT](https://img.shields.io/badge/MIT-3-64748b?style=flat-square) ![GPL-3.0](https://img.shields.io/badge/GPL--3.0-3-64748b?style=flat-square) ![None](https://img.shields.io/badge/None-1-64748b?style=flat-square)

"Custom" or "None" means GitHub could not match a standard SPDX licence, often because of extra terms or an undeclared licence. Read the project licence before you use it commercially.

## Official references

- [LHDN](https://www.hasil.gov.my/) - The Malaysian tax authority site, including e-invoice guidelines and notices. Prefer current official guideline PDFs over third-party summaries.
- [MyInvois e-Invoice APIs](https://sdk.myinvois.hasil.gov.my/einvoicingapi/) - The official API reference for TIN validation, document submission, cancellation, rejection, retrieval, search and related operations.
- [MyInvois portal](https://myinvois.hasil.gov.my/) - The official taxpayer portal for the MyInvois system. Use the pre-production and production URLs published by LHDN for the environment you intend.
- [MyInvois SDK](https://sdk.myinvois.hasil.gov.my/) - Official LHDN documentation of the APIs taxpayer systems use to integrate with MyInvois.

## Verified MyInvois integrations and SDKs

- [danieyal/myinvois-python](https://github.com/danieyal/myinvois-python) - An unofficial Python SDK for MyInvois, including OAuth2, UBL 2.1 models, signing and submission. The README describes it as beta and not yet verified end-to-end against a live LHDN environment. ![Stars](https://img.shields.io/github/stars/danieyal/myinvois-python?style=flat-square&label=%E2%AD%90)
- [ERPGulf MyInvois](https://github.com/ERPGulf/myinvois) - A Frappe and ERPNext app that submits invoices and related document types to the MyInvois APIs. This is a separate app, not the ERPNext core repository. Test in LHDN pre-production before production use. ![Stars](https://img.shields.io/github/stars/ERPGulf/myinvois?style=flat-square&label=%E2%AD%90)
- [klsheng/myinvois-php-sdk](https://github.com/klsheng/myinvois-php-sdk) - A PHP client library for the MyInvois APIs. This is an SDK, not an accounting system; you still have to implement document mapping, signing and error handling. ![Stars](https://img.shields.io/github/stars/klsheng/myinvois-php-sdk?style=flat-square&label=%E2%AD%90)
- [Odoo Malaysia e-invoicing](https://github.com/odoo/odoo/tree/20.0/addons/l10n_my_edi) - The official Odoo l10n_my_edi module for submitting invoices to MyInvois. Official Odoo 20 docs say the taxpayer must add ODOO S.A. as a MyTax intermediary. The module is LGPL-3 in the Community tree.
- [Odoo Malaysia e-invoicing for POS](https://github.com/odoo/odoo/tree/20.0/addons/l10n_my_edi_pos) - The official Odoo l10n_my_edi_pos module for sending POS and consolidated POS invoices to MyInvois, using the same intermediary architecture. Confirm availability in your edition.
- [syukranDev/e-invoice-sdk-nodejs](https://github.com/syukranDev/e-invoice-sdk-nodejs) - A Node.js SDK aimed at LHDN e-invoicing and MyInvois. Verify against the current official API and pre-production before production use. Stale: last push 2024-07-30, more than 12 months before 2026-11-30. ![Stars](https://img.shields.io/github/stars/syukranDev/e-invoice-sdk-nodejs?style=flat-square&label=%E2%AD%90)

## Verified Malaysia localization in Odoo

- [Odoo Malaysia Accounting](https://github.com/odoo/odoo/tree/20.0/addons/l10n_my) - The official l10n_my fiscal localization package. Odoo 20 docs describe default SST taxes and Malaysian company and product fields. This is fiscal localization, not by itself a complete MyInvois integration.
- [Odoo Malaysia Accounting Reports](https://github.com/odoo/odoo/tree/20.0/addons/l10n_my_reports) - Official Odoo 20 docs list SST-02 tax reports under l10n_my_reports. Many Odoo *_reports modules have historically shipped with Enterprise; confirm the edition you are licensed to run.
- [Odoo Malaysia UBL PINT](https://github.com/odoo/odoo/tree/20.0/addons/l10n_my_ubl_pint) - The official l10n_my_ubl_pint module, documented as providing features required to export invoices in PINT format.

## Community documentation

- [myinvois-docs](https://github.com/deadboy18/myinvois-docs) - Community-maintained developer documentation for MyInvois. It is not an official LHDN publication; re-verify operational details against official sources. ![Stars](https://img.shields.io/github/stars/deadboy18/myinvois-docs?style=flat-square&label=%E2%AD%90)

## Generic tools that need integration

- [Akaunting](https://github.com/akaunting/akaunting) - Self-hosted accounting. No MyInvois support is claimed here. ![Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=flat-square&label=%E2%AD%90)
- [Chatwoot](https://github.com/chatwoot/chatwoot) - A self-hosted customer support inbox. Open-core: everything outside `enterprise/` is MIT, while `enterprise/` uses the proprietary Chatwoot Enterprise License, and production use of it needs a Chatwoot Enterprise subscription. WhatsApp access, when used, should go through Meta official Cloud or Business APIs and is subject to Meta terms. This is not a Malaysia-specific product. ![Stars](https://img.shields.io/github/stars/chatwoot/chatwoot?style=flat-square&label=%E2%AD%90)
- [Dolibarr](https://github.com/Dolibarr/dolibarr) - A modular open-source ERP and CRM. No verified MyInvois or Malaysian statutory module is claimed here. ![Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=flat-square&label=%E2%AD%90)
- [ERPNext](https://github.com/frappe/erpnext) - An open-source ERP with accounting, inventory, CRM and POS. Malaysia MyInvois support documented above is the ERPGulf app, not a feature verified here in ERPNext core. ![Stars](https://img.shields.io/github/stars/frappe/erpnext?style=flat-square&label=%E2%AD%90)
- [Frappe HR](https://github.com/frappe/hrms) - Open-source HR and payroll on the Frappe framework. No verified EPF, SOCSO, EIS or PCB implementation is claimed here. ![Stars](https://img.shields.io/github/stars/frappe/hrms?style=flat-square&label=%E2%AD%90)
- [Invoice Ninja](https://github.com/invoiceninja/invoiceninja) - Self-hosted invoicing and client billing. Elastic License 2.0, which is source-available and not OSI-approved. No MyInvois support is claimed here. ![Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=flat-square&label=%E2%AD%90)
- [Odoo Community](https://github.com/odoo/odoo) - Open-source ERP, CRM, POS and accounting. The repository is LGPLv3. Odoo Enterprise is a separate proprietary product. Malaysia-specific behaviour should be taken from the verified modules above, not assumed for every official app. ![Stars](https://img.shields.io/github/stars/odoo/odoo?style=flat-square&label=%E2%AD%90)

## Related lists

Other lists in the Awesome Craft series:

- [Awesome Craft](https://github.com/EdisonTKPcom/Awesome-Craft) - A curated list of open-source, self-hostable alternatives to popular SaaS tools.
- [Awesome Craft 3DPrinting](https://github.com/EdisonTKPcom/Awesome-Craft-3DPrinting) - A curated list of open-source 3D printing tools, including slicers, firmware, printer hosts, CAD and model tools, mesh repair, printer designs, resin tools and AI print-failure detection.
- [Awesome Craft Agents](https://github.com/EdisonTKPcom/Awesome-Craft-Agents) - A curated list of open-source chat apps, coding agents, self-hosted agent bots, workflow automation and image-generation UIs.
- [Awesome Craft AI](https://github.com/EdisonTKPcom/Awesome-Craft-AI) - A curated list of open-source, self-hostable AI runtimes, servers, Hugging Face libraries and related infrastructure.
- [Awesome Craft AWS](https://github.com/EdisonTKPcom/Awesome-Craft-AWS) - A curated list of open-source tools for Amazon Web Services, including official SDKs and CLIs, infrastructure as code, local emulators, EKS and container tools, serverless frameworks, AI tooling, cost and FinOps utilities, security posture tools and learning material.
- [Awesome Craft Azure](https://github.com/EdisonTKPcom/Awesome-Craft-Azure) - A curated list of open-source Azure tools, including official SDKs and CLIs, Bicep and other infrastructure as code, Functions and Container Apps tooling, local emulators, AKS and cloud-native tools, Azure AI samples, cost and governance, and security posture tools.
- [Awesome Craft Bitcoin](https://github.com/EdisonTKPcom/Awesome-Craft-Bitcoin) - A curated list of open-source Bitcoin full nodes, Lightning implementations, wallets, libraries, explorers, hardware-wallet firmware and self-hosted node operating systems.
- [Awesome Craft BSC](https://github.com/EdisonTKPcom/Awesome-Craft-BSC) - A curated list of verified open-source clients, SDKs, dev tools and protocol code for BNB Smart Chain and opBNB.
- [Awesome Craft Canva](https://github.com/EdisonTKPcom/Awesome-Craft-Canva) - A curated list of open-source tools in the Canva ecosystem, including official Apps SDK and Connect API starter kits, Canva CLI and n8n tooling, agent skills and MCP clients, community Connect API integrations, and open-source design editors, canvas libraries and programmatic graphics tools.
- [Awesome Craft ClickUp](https://github.com/EdisonTKPcom/Awesome-Craft-ClickUp) - A curated list of open-source ClickUp tools, including API clients, CLIs, MCP servers and self-hosted project-management alternatives.
- [Awesome Craft CodeGen](https://github.com/EdisonTKPcom/Awesome-Craft-CodeGen) - A curated list of open-source code-generation tools, including open code models, DeepSeek models and tooling, coding harnesses, app and UI generators, IDE assistants, review and test generators, local serving, benchmarks and prompt collections.
- [Awesome Craft Copilot](https://github.com/EdisonTKPcom/Awesome-Craft-Copilot) - A curated list of open-source tools for Microsoft 365 Copilot, including the Agents Toolkit, declarative agents, Copilot Studio, Graph connectors, the Agents SDK, samples and prompt libraries.
- [Awesome Craft Creative](https://github.com/EdisonTKPcom/Awesome-Craft-Creative) - A curated list of open-source creative apps, including the storytold Craft App Suite and tools for photo, video, animation, 3D, audio and design.
- [Awesome Craft CUDA](https://github.com/EdisonTKPcom/Awesome-Craft-CUDA) - A curated list of open-source CUDA learning material, kernel libraries, tooling and portability projects.
- [Awesome Craft Cybersecurity](https://github.com/EdisonTKPcom/Awesome-Craft-Cybersecurity) - A curated list of open-source cybersecurity tools, including recon and scanning, web app testing, vulnerability and secrets scanning, SIEM and detection, network monitoring and IDS, cloud and container security, forensics, threat intelligence and AI security.
- [Awesome Craft Databricks](https://github.com/EdisonTKPcom/Awesome-Craft-Databricks) - A curated list of open-source tools in the Databricks ecosystem, including Apache Spark and Delta Lake, Unity Catalog, MLflow, Mosaic training libraries, official SDKs and CLIs, SQL connectors, Terraform and dbt tooling, Databricks Labs utilities, and lakehouse interop projects.
- [Awesome Craft DeepSeek](https://github.com/EdisonTKPcom/Awesome-Craft-DeepSeek) - A curated list of official DeepSeek repositories and open-source harnesses, serving engines, eval tools and fine-tuning stacks that work with DeepSeek models.
- [Awesome Craft DesignSystem](https://github.com/EdisonTKPcom/Awesome-Craft-DesignSystem) - A curated list of open-source design-system tools, including design editors and Figma alternatives, component libraries, company design systems, design tokens, documentation workshops, Figma API and MCP tools, AI design-to-code agents and accessibility linters.
- [Awesome Craft DevOps](https://github.com/EdisonTKPcom/Awesome-Craft-DevOps) - A curated list of open-source, self-hostable alternatives to popular DevOps and hosting SaaS tools.
- [Awesome Craft DNA](https://github.com/EdisonTKPcom/Awesome-Craft-DNA) - A curated list of open-source tools for DNA, genomics and synthetic biology.
- [Awesome Craft Dynamics365](https://github.com/EdisonTKPcom/Awesome-Craft-Dynamics365) - A curated list of open-source tools for Microsoft Dynamics 365, Dataverse and Power Platform, including admin toolboxes, PCF controls, CLI and ALM, SDKs, testing, starter kits and data migration.
- [Awesome Craft Ethereum](https://github.com/EdisonTKPcom/Awesome-Craft-Ethereum) - A curated list of verified open-source Ethereum clients, SDKs, dev frameworks, wallets and security tools.
- [Awesome Craft EV](https://github.com/EdisonTKPcom/Awesome-Craft-EV) - A curated list of open-source software and hardware for electric vehicles and charging.
- [Awesome Craft GCP](https://github.com/EdisonTKPcom/Awesome-Craft-GCP) - A curated list of open-source tools for Google Cloud, including official client libraries, Terraform and Pulumi providers, the Cloud Foundation Toolkit, GKE and container tools, local emulators, Functions Framework and Cloud Run samples, data and BigQuery tools, Vertex AI and MCP tooling, security and FinOps utilities and learning material.
- [Awesome Craft Gemini](https://github.com/EdisonTKPcom/Awesome-Craft-Gemini) - A curated list of open-source tools around Google Gemini and NotebookLM, including official CLIs and SDKs, cookbooks, the Agent Development Kit, NotebookLM alternatives, podcast generators and unofficial NotebookLM tooling.
- [Awesome Craft GitHub](https://github.com/EdisonTKPcom/Awesome-Craft-GitHub) - A curated list of open-source tools for GitHub and GitHub Copilot, including the gh CLI and extensions, GitHub Actions, Octokit SDKs, the GitHub MCP server, Copilot SDK and CLI, prompt collections, Copilot alternatives, Probot apps, self-hosted runners and GitHub Pages tooling.
- [Awesome Craft GTA6](https://github.com/EdisonTKPcom/Awesome-Craft-GTA6) - A curated list of open-source tools around Grand Theft Auto, centred on the GTA V and RAGE-engine ecosystem that later GTA VI PC tooling may build on, including script hooks and SDKs, FiveM and roleplay frameworks, RAGE asset tools, map and data projects, loaders and learning material.
- [Awesome Craft Hardware](https://github.com/EdisonTKPcom/Awesome-Craft-Hardware) - A curated list of open-source tools for PCB, FPGA, ASIC and chip design.
- [Awesome Craft HomeRobot](https://github.com/EdisonTKPcom/Awesome-Craft-HomeRobot) - A curated list of open-source home robots, centred on robot vacuums, including open vacuum builds, cloud-free firmware and local control for vacuums you own, Home Assistant integrations and map cards, ROS 2 home navigation, mobile manipulators and lawn-mower robots.
- [Awesome Craft Hyperliquid](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperliquid) - A curated list of verified open-source SDKs, node tools, analytics and community libraries for the Hyperliquid ecosystem.
- [Awesome Craft Hyperloop](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperloop) - A curated list of open-source hyperloop student-pod software, control and BMS firmware, levitation and propulsion models, and related simulation tools.
- [Awesome Craft ImageGen](https://github.com/EdisonTKPcom/Awesome-Craft-ImageGen) - A curated list of open-source image generation tools, including open models, local UIs, libraries, LoRA trainers, ControlNet and editing, upscaling, ComfyUI node packs, and serving and acceleration.
- [Awesome Craft Jarvis](https://github.com/EdisonTKPcom/Awesome-Craft-Jarvis) - A curated list of open-source tools to run a personal JARVIS-style AI assistant locally, including dashboards, agent runtimes, voice, MCP connections and memory.
- [Awesome Craft macOS](https://github.com/EdisonTKPcom/Awesome-Craft-macOS) - A curated list of open-source macOS apps and tools, including window managers, menu bar utilities, launchers, package managers, terminals, system utilities, media tools, virtualization, Swift development and privacy tools.
- [Awesome Craft Mars](https://github.com/EdisonTKPcom/Awesome-Craft-Mars) - A curated list of open-source tools and open data for Mars missions and settlement planning.
- [Awesome Craft Microsoft365](https://github.com/EdisonTKPcom/Awesome-Craft-Microsoft365) - A curated list of open-source tools for Microsoft 365, including Microsoft Graph SDKs and CLIs, PnP libraries, SharePoint Framework samples and tools, Teams and Office add-in tooling, Entra and Exchange admin and security-assessment tools, and learning resources.
- [Awesome Craft Monday](https://github.com/EdisonTKPcom/Awesome-Craft-Monday) - A curated list of open-source monday.com tools, including official SDKs and CLIs, the apps framework and examples, MCP servers, integrations, and self-hosted board and project-management alternatives.
- [Awesome Craft Neuralink](https://github.com/EdisonTKPcom/Awesome-Craft-Neuralink) - A curated list of open-source tools adjacent to intracortical brain-computer interfaces, including spike sorting, neural decoding, data standards and open recording hardware.
- [Awesome Craft Neuro](https://github.com/EdisonTKPcom/Awesome-Craft-Neuro) - A curated list of open-source tools for brain-computer interfaces, electrophysiology and neurotechnology.
- [Awesome Craft Notion](https://github.com/EdisonTKPcom/Awesome-Craft-Notion) - A curated list of open-source Notion tools, including official SDKs, MCP servers, exporters, renderers and self-hosted wiki and workspace alternatives.
- [Awesome Craft PersonalFinance](https://github.com/EdisonTKPcom/Awesome-Craft-PersonalFinance) - A curated list of open-source personal-finance tools, including budgeting and money trackers, plain-text and double-entry bookkeeping, investment and portfolio trackers, mortgage and housing calculators, shared expenses, tax helpers and rental management.
- [Awesome Craft QuantumComputing](https://github.com/EdisonTKPcom/Awesome-Craft-QuantumComputing) - A curated list of open-source quantum computing tools, including SDKs, simulators, compilers, error-correction libraries, quantum chemistry packages and learning repositories.
- [Awesome Craft Robotics](https://github.com/EdisonTKPcom/Awesome-Craft-Robotics) - A curated list of open-source robotics software and hardware, including Microduck, Unitree SDKs, open humanoids, arms, simulation and middleware.
- [Awesome Craft Salesforce](https://github.com/EdisonTKPcom/Awesome-Craft-Salesforce) - A curated list of open-source tools for Salesforce development, including CLI and DX tools, Lightning Web Components, Apex frameworks, DevOps and CI, data tools, client libraries and AI integrations.
- [Awesome Craft SAP](https://github.com/EdisonTKPcom/Awesome-Craft-SAP) - A curated list of open-source tools for SAP landscapes, including ABAP tooling, CAP plugins, OpenUI5 and Fiori tools, BTP SDKs, connectors, testing, CI/CD and community samples.
- [Awesome Craft SecondBrain](https://github.com/EdisonTKPcom/Awesome-Craft-SecondBrain) - A curated list of open-source tools for a personal second brain, including knowledge apps, LLM memory layers, RAG over notes, capture tools, MCP servers and knowledge graphs.
- [Awesome Craft Solana](https://github.com/EdisonTKPcom/Awesome-Craft-Solana) - A curated list of verified open-source Solana clients, SDKs, frameworks, explorers and program libraries.
- [Awesome Craft Space](https://github.com/EdisonTKPcom/Awesome-Craft-Space) - A curated list of open-source tools for spaceflight and rockets, covering orbit simulation, telemetry, launch data and more.
- [Awesome Craft Spark](https://github.com/EdisonTKPcom/Awesome-Craft-Spark) - A curated list of open-source natural-language prompt-to-app builders in the spirit of the retired GitHub Spark, including local and in-browser builders, self-hosted builder platforms, artifact and UI generators, archived legacy generators, and the sandboxes and runtimes they run on.
- [Awesome Craft Starlink](https://github.com/EdisonTKPcom/Awesome-Craft-Starlink) - A curated list of open-source tools for Starlink and other LEO satellite internet systems.
- [Awesome Craft Steam](https://github.com/EdisonTKPcom/Awesome-Craft-Steam) - A curated list of open-source tools around the Steam platform and PC gaming, including Proton and Wine compatibility, Steam Deck and SteamOS, library tools, Steamworks wrappers, the Steam Web API, dedicated servers, workshop modding and overlays.
- [Awesome Craft UFO](https://github.com/EdisonTKPcom/Awesome-Craft-UFO) - A curated list of open-source tools for sky observation and UAP-related data work, including all-sky cameras, meteor and fireball detection, aircraft and satellite identification, and planetarium software.
- [Awesome Craft Video](https://github.com/EdisonTKPcom/Awesome-Craft-Video) - A curated list of open-source video-making tools, including programmatic video, short-video automation, captions, FFmpeg tooling, cutting and assembly, screen recording and motion-graphics runtimes.
- [Awesome Craft VideoGen](https://github.com/EdisonTKPcom/Awesome-Craft-VideoGen) - A curated list of open-source video generation tools, including open text-to-video and image-to-video models, portrait animation, ComfyUI video workflows, video LoRA training, interpolation and upscaling, acceleration and evaluation.
- [Awesome Craft Web3](https://github.com/EdisonTKPcom/Awesome-Craft-Web3) - A curated list of open-source DEX protocol code, self-custody software, indexers, frameworks and Blockchain infrastructure.

## Star history

[![Star History Chart](https://api.star-history.com/chart?repos=EdisonTKPcom/Awesome-Craft-Malaysia&amp;type=Date)](https://www.star-history.com/#EdisonTKPcom/Awesome-Craft-Malaysia&Date)

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

<div align="center">

If this list is useful, give it a ⭐ so others can find it.

</div>
