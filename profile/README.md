<p align="center">
  <img src="https://datadock-labs.github.io/assets/datadock.png" alt="DataDock Labs" width="88" height="88" />
</p>

<h1 align="center">DataDock Labs</h1>

<p align="center">
  Deterministic, zero-dependency, zero-egress security, compliance, and developer-safety tools across JetBrains IDEs, VS Code / Open VSX (+ <code>stdio</code> MCP), Azure DevOps, GitHub Marketplace, Atlassian Cloud, monday.com, and modern browsers.
</p>

<p align="center">
  <a href="https://datadock-labs.github.io/">Website</a> ·
  <a href="https://plugins.jetbrains.com/vendor/datadock-labs">JetBrains Marketplace</a> ·
  <a href="https://marketplace.visualstudio.com/publishers/datadock-labs">VS Code &amp; Azure DevOps</a> ·
  <a href="https://open-vsx.org/namespace/datadock-labs">Open VSX (Verified)</a> ·
  <a href="https://datadock-labs.github.io/llms.txt">llms.txt</a> ·
  <a href="https://datadock-labs.github.io/support.html">Support</a> ·
  <a href="https://datadock-labs.github.io/terms.html">Terms</a>
</p>

---

### Live Products & Open-Source Tools

#### VS Code Marketplace, Open VSX & `stdio` MCP (10/10 Live & Verified)
| Extension | Stores | Highlights |
|---|---|---|
| **AI-Agent Safety Rail & Policy Workbench** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.ai-agent-safety-rail) · [Open VSX](https://open-vsx.org/extension/datadock-labs/ai-agent-safety-rail) · [Source](https://github.com/datadock-labs/ai-agent-safety-rail) | Local pre-commit & `stdio` MCP safety rail for AI coding agents (`.datadock-policy.json`) |
| **EU CRA SBOM & OSS License Auditor** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.eu-cra-sbom-auditor) · [Open VSX](https://open-vsx.org/extension/datadock-labs/eu-cra-sbom-auditor) | Offline CycloneDX 1.6 / SPDX 2.3 / BSI TR-03183-2 SBOMs, copyleft & AI-slopsquatting |
| **Cert & TLS SC-081v3 Config Inspector** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.cert-tls-config-inspector) · [Open VSX](https://open-vsx.org/extension/datadock-labs/cert-tls-config-inspector) | CA/B Forum SC-081v3 (200d/100d/47d) X.509 & Nginx/K8s/Docker/Spring TLS guard |
| **IaC & Cloud FinOps Security Guard** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.iac-finops-security-guard) · [Open VSX](https://open-vsx.org/extension/datadock-labs/iac-finops-security-guard) | Zero-binary Terraform, Kubernetes, Helm & Dockerfile blast-radius + FinOps guard |
| **SQL & Migration Safety Guard** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.sql-migration-safety-guard) · [Open VSX](https://open-vsx.org/extension/datadock-labs/sql-migration-safety-guard) | Offline Flyway, Liquibase, Prisma, Alembic, EF Core & SQL destructive-DDL guard |
| **API Contract & OWASP API Top 10 Guard** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.api-contract-owasp-guard) · [Open VSX](https://open-vsx.org/extension/datadock-labs/api-contract-owasp-guard) | OpenAPI, AsyncAPI, Swagger & Protobuf breaking-change diff + OWASP API Top 10 |
| **CI/CD Supply-Chain & MCP Security Guard** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.cicd-mcp-security-guard) · [Open VSX](https://open-vsx.org/extension/datadock-labs/cicd-mcp-security-guard) | GitHub Actions, GitLab CI, Azure Pipelines, npm lifecycle & AI-agent MCP config auditor |
| **EAA (EN 301 549) & WCAG 2.2 Auditor** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.eaa-wcag-a11y-auditor) · [Open VSX](https://open-vsx.org/extension/datadock-labs/eaa-wcag-a11y-auditor) | Offline HTML/JSX/TSX/Vue/Svelte/Angular/CSS accessibility auditor + VPAT evidence |
| **Event Schema Evolution Guard** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.event-schema-evolution-guard) · [Open VSX](https://open-vsx.org/extension/datadock-labs/event-schema-evolution-guard) | Offline Kafka, Avro, Protobuf & AsyncAPI wire-compatibility & tag-reuse guard |
| **GDPR / HIPAA / SOC 2 PII Auditor** | [VS Code](https://marketplace.visualstudio.com/items?itemName=datadock-labs.gdpr-pii-residency-auditor) · [Open VSX](https://open-vsx.org/extension/datadock-labs/gdpr-pii-residency-auditor) | Offline PII/PHI leak, sensitive logging, cross-border residency & GDPR Art. 30 auditor |

#### GitHub Marketplace Actions (`node24`, 6/6 Live)
| Action | Marketplace & Source | Highlights |
|---|---|---|
| **AI-PR & Shift-Left Policy Gate** | [Marketplace](https://github.com/marketplace/actions/ai-pr-shift-left-policy-gate) · [Source](https://github.com/datadock-labs/ai-pr-policy-gate) | 10 deterministic AI-PR security & hygiene rules, SARIF 2.1.0, zero API keys |
| **EU CRA SBOM & Supply-Chain Policy Gate** | [Marketplace](https://github.com/marketplace/actions/eu-cra-sbom-supply-chain-policy-gate) · [Source](https://github.com/datadock-labs/cra-sbom-supply-gate) | CycloneDX 1.6 / SPDX 2.3 SBOMs, copyleft & AI-slopsquatting checks |
| **API Contract Diff & IaC Blast-Radius Gate** | [Marketplace](https://github.com/marketplace/actions/api-contract-diff-iac-blast-radius-gate) · [Source](https://github.com/datadock-labs/api-iac-blast-gate) | OpenAPI/Protobuf breaking diff, OWASP API Top 10, Terraform/K8s/Docker guards |
| **SQL & DB Migration Safety Gate** | [Marketplace](https://github.com/marketplace/actions/sql-db-migration-safety-gate) · [Source](https://github.com/datadock-labs/sql-migration-safety-gate) | 16 multi-engine SQL/DDL & lock rules (Flyway, Liquibase, Prisma, Alembic, EF Core) |
| **X.509 & TLS SC-081v3 Compliance Gate** | [Marketplace](https://github.com/marketplace/actions/x-509-tls-sc-081v3-compliance-gate) · [Source](https://github.com/datadock-labs/cert-tls-sc081v3-gate) | CA/B Forum SC-081v3 (200d/100d/47d) cert expiry & K8s/Nginx/Terraform/Bicep TLS |
| **Event Schema Breaking-Change Gate** | [Marketplace](https://github.com/marketplace/actions/event-schema-breaking-change-gate) · [Source](https://github.com/datadock-labs/event-schema-breaking-gate) | Kafka, Avro, Protobuf & AsyncAPI wire-compatibility (`BACKWARD`/`FORWARD`/`FULL`) |

#### Azure DevOps Marketplace (`Node24`, 5/5 Live)
| Task | Store | Highlights |
|---|---|---|
| **DevSecOps & EU CRA Compliance Gate** | [Azure DevOps](https://marketplace.visualstudio.com/items?itemName=datadock-labs.devsecops-cra-gate) | EU CRA SBOM (.NET/NuGet + 6 lockfiles), Bicep/ARM/Terraform/K8s & pipeline hygiene |
| **SQL & DB Migration Safety Gate** | [Azure DevOps](https://marketplace.visualstudio.com/items?itemName=datadock-labs.sql-migration-safety-gate) | EF Core, Dacpac/T-SQL, Flyway, Liquibase & Prisma destructive DDL / lock guard |
| **API & Event Schema Breaking-Change Gate** | [Azure DevOps](https://marketplace.visualstudio.com/items?itemName=datadock-labs.api-event-schema-gate) | OpenAPI, Swagger, Avro, Protobuf & AsyncAPI breaking-change + OWASP API Top 10 |
| **X.509 / TLS SC-081v3 Compliance Gate** | [Azure DevOps](https://marketplace.visualstudio.com/items?itemName=datadock-labs.cert-tls-sc081v3-gate) | CA/B Forum SC-081v3 certificate lifespan & Bicep/K8s/Nginx TLS security |
| **GDPR / HIPAA / SOC 2 PII Compliance Gate** | [Azure DevOps](https://marketplace.visualstudio.com/items?itemName=datadock-labs.gdpr-pii-compliance-gate) | PII/PHI logging, unencrypted storage & cross-border residency drift guard |

#### JetBrains Marketplace (4 Live · 5 Under Review)
| Plugin | Store | Highlights |
|---|---|---|
| **Cert & Config Inspector** | [JetBrains](https://plugins.jetbrains.com/plugin/37715-cert--config-inspector) | 100% offline X.509/JKS/PKCS12 & Spring/Docker/K8s/Nginx TLS compliance + SARIF 2.1.0 |
| **SQL & Migration Safety Guard** | [JetBrains](https://plugins.jetbrains.com/plugin/37716-sql--migration-safety-guard) | 10 deterministic offline SQL, Flyway & Liquibase migration safety rules |
| **EU CRA SBOM & License Auditor** | [JetBrains](https://plugins.jetbrains.com/plugin/37727-eu-cra-sbom--license-auditor) | Offline CycloneDX 1.6 / SPDX 2.3 SBOMs across 6 ecosystems + copyleft & slopsquatting |
| **API Contract & OWASP Guard** | [JetBrains](https://plugins.jetbrains.com/plugin/37728-api-contract--owasp-guard) | Offline OpenAPI/AsyncAPI/Protobuf breaking-change diff + OWASP API Top 10 (2023) |

#### Browsers, Workspace & Companion CLI Tools
| Tool | Ecosystem | Highlights |
|---|---|---|
| **QA Evidence Packager** | [Chrome](https://chromewebstore.google.com/detail/qa-evidence-packager-%E2%80%94-lo/dnkeinkjaghejhlgmplibedhahgenknp) · [Edge](https://microsoftedge.microsoft.com/addons/detail/gcknphehgiifllighociemacnmgfdalm) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/qa-evidence-packager/) | 100% local bug/audit evidence bundles with default-ON secret/PII redaction |
| **Shadow-AI Prompt DLP Guard** | [Chrome](https://chromewebstore.google.com/detail/middpbfjimahopjhjapodgghihikilkf) · [Edge](https://microsoftedge.microsoft.com/addons/detail/gdhhliilhfjmoebgnpahahfigmoppbjc) *(Chrome & Firefox under review)* | 100% local browser prompt DLP firewall masking API keys, JWTs, IBANs & PII |
| **Confluence CQL Validator & Connect EOL CLI** | [Web](https://datadock-labs.github.io/search-tables/cql-validator.html) · [MIT CLI](https://github.com/datadock-labs/confluence-cql-connect-audit) | Offline Confluence CQL syntax linter, builder & 31 Jan 2027 Connect EOL audit |
| **Table Totals & CSV Export** | [Google Workspace](https://workspace.google.com/marketplace/app/table_totals_csv_export/374395998091) | Deterministic Google Docs table sum, average & RFC 4180 CSV export |
| **Tidy Screenshot** | [Chrome, Edge & Firefox](https://datadock-labs.github.io/tidy-screenshot/) | Privacy-first screenshot extension in 18 languages |

### Engineering Principles
- **Zero external egress & zero PII collection** — every analyzer runs locally or inside the host platform's sandbox (`Runs on Atlassian`, stateless `monday code` EU, local IDE/runner/browser).
- **Deterministic outputs** — canonical JSON, SARIF 2.1.0, formula-safe RFC 4180 CSV, and FIPS 180-4 SHA-256 integrity digests.
- **Contact:** `datadocklabs@gmail.com` · [Support & Privacy Policies](https://datadock-labs.github.io/support.html)
