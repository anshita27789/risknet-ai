# RiskNet AI — Payment Risk Intelligence Platform

RiskNet AI is a full-stack payment-risk intelligence platform designed to help analysts investigate coordinated abuse rather than evaluate each transaction in isolation.

## Key capabilities

- Transaction intelligence dashboard with searchable transactions and risk filters.
- Risk scoring using signals such as amount deviation, account age, velocity, failed attempts, device/IP reuse, location changes, merchant risk and network risk.
- Relationship graph connecting users, devices, IP addresses, merchants, payment clusters and transactions.
- Deterministic policy decisions: **APPROVE**, **STEP-UP**, **MANUAL REVIEW** or **DECLINE**.
- Evidence-grounded AI investigator that explains findings; it does not make the final payment decision.
- Attack and policy simulators for exploring fraud-detection and customer-friction trade-offs.
- Python dataset generation and scikit-learn model evaluation workflows.

## Technology

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express, tRPC
- **Database:** MySQL with Drizzle ORM
- **ML/data:** Python, pandas, NumPy, scikit-learn
- **UI:** Tailwind CSS and reusable React components

## Run locally

Requirements: Node.js 20+, pnpm, and Python 3.11+ for the ML scripts.

```bash
pnpm install
pnpm dev
```

Useful scripts:

```bash
pnpm check
pnpm test
pnpm build
```

For the ML workflow, install the Python dependencies from `requirements.txt` and follow the scripts and data-generation instructions in the source archive.

## Repository contents

The complete project source is currently stored in the `risknet-ai-github.zip` archive in this repository. Extract it before running the project. The repository also contains a duplicate archive with the same Git object; it can be cleaned up later once the canonical archive is confirmed.

## Decision boundary

The AI investigator is explanatory only. Final payment actions are produced by the deterministic policy engine, keeping authorization decisions auditable and separate from generated narratives.

## Author

Anshita Nautiyal
