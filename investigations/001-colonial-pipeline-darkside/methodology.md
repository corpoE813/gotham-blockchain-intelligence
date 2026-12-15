# Methodology — Project 001

## Objective

Document a transparent, repeatable public-source workflow for reviewing a Bitcoin transaction cited in the public reporting surrounding the Colonial Pipeline / DarkSide ransomware investigation.

## Tools actually used

- **Chainalysis** — blockchain intelligence platform used during the investigation for tracing and analytical pivots.
- **Mempool.space** — public Bitcoin explorer used to inspect transaction details, block context, inputs, outputs, and subsequent UTXO activity.
- **Blockchain.com Explorer** — additional public explorer used as a transaction reference.
- **U.S. Department of Justice public materials** — establish the investigative context and identify the transaction pivot discussed in the case study.

## Workflow

### 1. Establish source context
- Locate the DOJ announcement and supporting affidavit.
- Record the issuing authority, publication context, and claims made by the source.
- Distinguish government-reported attribution from facts independently observable on the public ledger.

### 2. Normalize the technical pivot
- Record the complete transaction ID exactly as published or used in the research.
- Preserve it as a text identifier; do not truncate it in evidence notes.
- Use the transaction ID to locate the public explorer record.

### 3. Inspect the transaction
Record the following fields where available:
- Transaction ID
- Block height and block date/time
- Input count and input values
- Output count and output values
- Transaction fee
- Referenced input and output transaction identifiers

For this project, the reviewed transaction has 2 inputs totaling 75 BTC and 2 outputs totaling 74.99960580 BTC, with a 0.00039420 BTC fee, in block 682,606 (May 8, 2021).

### 4. Analyze and cross-check
- Use Chainalysis to support blockchain tracing and examine the transaction's analytical context.
- Use Mempool.space to independently inspect the public transaction record and follow visible output spends.
- Use Blockchain.com Explorer as an additional public-ledger reference.
- Preserve transaction hashes and distinguish platform-generated labels or heuristics from facts directly visible on-chain.

### 5. Follow UTXO flows cautiously
- Review whether outputs are later spent.
- Follow subsequent transaction references to understand the movement and splitting or consolidation of value.
- Record every hop with its transaction ID and source.
- Avoid treating a likely change output or common-input cluster as conclusive proof of common ownership.
- Do not assign an exchange, service, or individual identity without a reliable attribution source.

### 6. Correlate, do not conflate
Compare ledger observations with the DOJ public account. Attribute claims to the source that made them. A temporal or transactional relationship is not automatically proof of identity, intent, or control.

### 7. Report confidence and limitations
For each conclusion, label whether it is:
- Directly observed on-chain.
- Reported by a named authority or source.
- An analytical inference.
- Unresolved due to missing off-chain evidence.

## Evidence-handling principles

- Preserve full transaction hashes and URLs.
- Record retrieval dates when conducting future updates.
- Keep raw observations separate from interpretation.
- Prefer primary sources for legal and investigative claims.
- Do not imply access to non-public law-enforcement or exchange data.
- Re-check explorer records before relying on them in a time-sensitive investigation.

## Reproducibility

A reviewer can reproduce the central transaction lookup using the [Mempool.space transaction page](https://mempool.space/tx/0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7) and the Blockchain.com Explorer link in [references.md](references.md). Chainalysis was used during the investigation for tracing and analytical pivots; its workspace, proprietary labels, and platform outputs are not included in this public repository.

## Analytical limitations

Public blockchain ledgers expose transaction flows, not the real-world identity of wallet controllers. Address clustering and change-output identification are heuristics. Exchange attribution generally requires external corroboration, and legal attribution should be tied to the specific public record that supports it.
