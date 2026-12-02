# RiskNet AI — Payment Risk Intelligence Platform

**A portfolio concept for investigating payment risk as a connected network rather than a collection of isolated transactions.**

RiskNet AI brings together transaction signals, entity relationships, risk scoring and analyst-facing explanations. The intended decision flow keeps deterministic policy outcomes separate from AI-generated narratives so that explanations do not silently become authorization decisions.

![Project](https://img.shields.io/badge/Project-Payment%20Risk%20Analytics-2563eb)
![Focus](https://img.shields.io/badge/Focus-Fraud%20Detection%20%7C%20Graph%20Analysis-0f766e)
![Status](https://img.shields.io/badge/Source%20distribution-ZIP%20archive-orange)

## Product capabilities

- Transaction dashboard with search and risk filters.
- Risk signals including amount deviation, account age, velocity, failed attempts, device/IP reuse, location changes, merchant risk and network risk.
- Relationship graph connecting users, devices, IP addresses, merchants, payment clusters and transactions.
- Deterministic policy outcomes: **APPROVE**, **STEP-UP**, **MANUAL REVIEW** or **DECLINE**.
- Analyst-facing AI investigator that summarises evidence; it does not make the final payment decision.
- Attack and policy simulations for exploring fraud-detection and customer-friction trade-offs.
- Python workflows for synthetic data generation and model evaluation.

## Technology

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express, tRPC
- **Database:** MySQL, Drizzle ORM
- **Data / ML:** Python, pandas, NumPy, scikit-learn
- **UI:** Tailwind CSS and reusable React components

## Source availability

The current repository stores the project source as a ZIP archive: [risknet-ai-github.zip](risknet-ai-github.zip). Download and extract the archive to inspect the application source.

The repository does not yet expose the extracted application files as browsable folders. Making the source directly navigable, documenting environment variables, and adding reproducible setup instructions are the next repository-maintenance priorities.

## Intended local setup

The archived project was prepared for a Node.js 20+, pnpm and Python 3.11+ environment. Exact setup steps, database configuration and environment variables should be confirmed against the extracted source before running:

```bash
pnpm install
pnpm dev
```

Useful scripts, if present in the extracted package:

```bash
pnpm check
pnpm test
pnpm build
```

## Decision boundary and responsible use

Risk scores and generated explanations are decision-support signals, not proof of fraud. Final payment actions should remain governed by deterministic, auditable policies and human review where appropriate. Use synthetic or authorised data only.

## Author

**Anshita Nautiyal** · [GitHub](https://github.com/anshita27789)
