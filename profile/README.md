<p align="center">
  <img src="https://datadock-labs.github.io/assets/datadock.png" alt="DataDock Labs" width="88" height="88" />
</p>

<h1 align="center">DataDock Labs</h1>

<p align="center">
  Deterministic, zero-dependency, zero-egress security, compliance, and developer-safety tools across JetBrains IDEs, VS Code, GitHub Marketplace, Atlassian Cloud, monday.com, and modern browsers.
</p>

<p align="center">
  <a href="https://datadock-labs.github.io/">Website</a> ·
  <a href="https://plugins.jetbrains.com/vendor/datadock-labs">JetBrains Marketplace</a> ·
  <a href="https://marketplace.visualstudio.com/publishers/datadock-labs">VS Code Marketplace</a> ·
  <a href="https://open-vsx.org/namespace/datadock-labs">Open VSX</a> ·
  <a href="https://datadock-labs.github.io/support.html">Support</a> ·
  <a href="https://datadock-labs.github.io/terms.html">Terms</a>
</p>

---

### Live Products & Open-Source Tools

| Tool | Ecosystem | Highlights |
|---|---|---|
| [**Cert & Config Inspector**](https://plugins.jetbrains.com/plugin/37715-cert--config-inspector) | JetBrains Marketplace (Free, MIT) | 100% offline X.509/JKS/PKCS12 & Spring/Docker/K8s/Nginx TLS compliance + SARIF 2.1.0 |
| [**SQL & Migration Safety Guard**](https://plugins.jetbrains.com/plugin/37716-sql--migration-safety-guard) | JetBrains Marketplace (Free, MIT) | 10 deterministic offline SQL, Flyway & Liquibase migration safety rules |
| [**EU CRA SBOM & License Auditor**](https://plugins.jetbrains.com/plugin/37727-eu-cra-sbom--license-auditor) | JetBrains Marketplace (Free, MIT) | Offline CycloneDX 1.6 / SPDX 2.3 SBOMs across 6 ecosystems + copyleft & AI-slopsquatting |
| [**API Contract & OWASP Guard**](https://plugins.jetbrains.com/plugin/37728-api-contract--owasp-guard) | JetBrains Marketplace (Free, MIT) | Offline OpenAPI/AsyncAPI/Protobuf breaking-change diff + OWASP API Top 10 (2023) |
| [**AI-Agent Safety Rail & Policy Workbench**](https://marketplace.visualstudio.com/items?itemName=datadock-labs.ai-agent-safety-rail) · [**Open VSX**](https://open-vsx.org/extension/datadock-labs/ai-agent-safety-rail) | VS Code, Open VSX & `stdio` MCP | Local pre-commit safety rail for AI coding agents (zero egress) |
| [**AI-PR & Shift-Left Policy Gate**](https://github.com/marketplace/actions/ai-pr-shift-left-policy-gate) | GitHub Marketplace (`node24`) | 10 deterministic security/policy rules, SARIF 2.1.0, zero API keys |
| [**EU CRA SBOM & Supply-Chain Policy Gate**](https://github.com/marketplace/actions/eu-cra-sbom-supply-chain-policy-gate) | GitHub Marketplace (`node24`) | CycloneDX 1.6 / SPDX 2.3 SBOMs, copyleft & AI-slopsquatting checks |
| [**API Contract Diff & IaC Blast-Radius Gate**](https://github.com/marketplace/actions/api-contract-diff-iac-blast-radius-gate) | GitHub Marketplace (`node24`) | OpenAPI/Protobuf breaking diff, OWASP API Top 10, Terraform/K8s/Docker guards |
| [**QA Evidence Packager**](https://chromewebstore.google.com/detail/qa-evidence-packager-%E2%80%94-lo/dnkeinkjaghejhlgmplibedhahgenknp) | Chrome, Edge & [Firefox](https://addons.mozilla.org/en-US/firefox/addon/qa-evidence-packager/) | 100% local bug/audit evidence bundles with default-ON secret/PII redaction |
| [**Confluence CQL Validator & Connect EOL CLI**](https://github.com/datadock-labs/confluence-cql-connect-audit) | Web + MIT CLI | Offline Confluence CQL syntax linter, builder, and Connect EOL readiness audit |
| [**Table Totals & CSV Export**](https://workspace.google.com/marketplace/app/table_totals_csv_export/374395998091) | Google Workspace Marketplace | Deterministic Google Docs table sum, average, and RFC 4180 CSV export |
| [**Tidy Screenshot**](https://datadock-labs.github.io/tidy-screenshot/) | Chrome, Edge & Firefox | Privacy-first screenshot extension in 18 languages |

### Engineering Principles
- **Zero external egress & zero PII collection** — every static analyzer runs locally or inside the platform's own sandbox (`Runs on Atlassian`, stateless `monday code` EU, local IDE/browser).
- **Deterministic outputs** — canonical JSON, SARIF 2.1.0, formula-safe RFC 4180 CSV, and SHA-256 integrity digests.
- **Contact:** `datadocklabs@gmail.com` · [Support & Privacy Policies](https://datadock-labs.github.io/support.html)
