# Project 001 — Ransomware Payment Tracing
## Colonial Pipeline / DarkSide

**Project:** Gotham Intelligence Group  
**Case study date:** November 2, 2026  
**Research type:** Open-source blockchain and financial intelligence review  
**Primary chain:** Bitcoin  
**Blockchain intelligence platform used:** Chainalysis  
**Public Bitcoin explorer used:** Mempool.space  
**Additional public explorer referenced:** Blockchain.com Explorer

## Executive summary

This case study examines publicly documented Bitcoin activity associated with the 2021 Colonial Pipeline ransomware incident. The analysis uses the U.S. Department of Justice (DOJ) public announcement and supporting affidavit as the attribution and investigative context, then uses a public Bitcoin block explorer to inspect the transaction identified in the research.

The transaction identifier reviewed was:

```text
0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7
```

The explorer record places the transaction in **Bitcoin block 682,606**, dated **May 8, 2021**. The transaction view reviewed showed **75 BTC in inputs**, **74.99960580 BTC in outputs**, and a **0.00039420 BTC transaction fee**.

The work demonstrates a multi-tool workflow: Chainalysis for blockchain intelligence and tracing analysis, Mempool.space for public Bitcoin transaction and UTXO inspection, and Blockchain.com Explorer as an additional public ledger reference. The workflow pivots from a government-published investigative account to reproducible blockchain records. It also illustrates a critical intelligence distinction: on-chain data establishes transaction mechanics and value movement; attribution to a ransomware operation or actor must be grounded in external evidence and clearly attributed to its source.

## Investigative question

What can be established from the publicly cited DOJ material and the identified Bitcoin transaction, and how should on-chain observations be separated from law-enforcement attribution?

## Scope

The review focused on:
- The public DOJ announcement and supporting affidavit concerning recovery of Bitcoin associated with the Colonial Pipeline investigation.
- Chainalysis for blockchain intelligence analysis and tracing of relevant Bitcoin activity.
- Mempool.space to inspect public transaction, block, input/output, and subsequent-spend details.
- The specified Bitcoin transaction and its explorer-visible block and transaction details.
- Inputs, outputs, transaction fee, timestamps/block context, and the traceability of subsequent UTXO movement as available through public explorer views.
- The distinction between observable blockchain facts and conclusions reported by law enforcement.

This is a bounded public-source case study. It does not claim access to private exchange records, KYC data, seized devices, investigative case files, or proprietary blockchain intelligence datasets.

## Key on-chain observation

| Field | Observed value |
|---|---|
| Transaction ID | `0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7` |
| Block | 682,606 |
| Block date | May 8, 2021 |
| Inputs shown | 75 BTC |
| Outputs shown | 74.99960580 BTC |
| Fee shown | 0.00039420 BTC |
| Explorer | Blockchain.com |

These values describe the transaction record reviewed in the public explorer. They are not, standing alone, proof of who controlled the input or output addresses.

## Findings and assessment

### 1. Public reporting provides the investigative context

The DOJ source documents the U.S. government's recovery action and its asserted connection to the Colonial Pipeline ransomware payment. That attribution is a statement made by the government in its public reporting and supporting legal materials.

### 2. The blockchain record provides independently inspectable transaction data

The transaction hash is a reproducible pivot. A reviewer can use it to inspect the transaction's block inclusion, inputs, outputs, and fee using a public Bitcoin explorer. These are properties of the public ledger, not identity claims.

### 3. Transaction tracing requires careful interpretation

Bitcoin uses a UTXO model. Outputs may later be spent, combined, or divided across additional transactions. Following those movements can establish a graph of value flows, but common-input ownership assumptions, change-address heuristics, and service attribution can introduce uncertainty. This case study does not treat an address cluster as a verified person or organization.

### 4. Attribution must remain source-qualified

Any link between the transaction, the ransomware payment, a wallet, and a particular actor should be stated with its evidentiary basis. This project distinguishes:
- **On-chain observation:** data visible in the Bitcoin ledger.
- **Source-reported attribution:** claims made by DOJ/FBI or other named authorities.
- **Analytical inference:** hypotheses that require corroboration and should not be presented as established fact.

## Intelligence value

This investigation demonstrates skills relevant to blockchain intelligence and financial crime analysis:
- Translating a public investigative report into traceable technical pivots.
- Validating transaction identifiers against public ledger data.
- Reading Bitcoin transaction inputs, outputs, fees, and block context.
- Applying UTXO-based reasoning to downstream tracing.
- Maintaining source provenance and confidence boundaries.
- Communicating technical findings without overstating attribution.

## Limitations and confidence

| Assessment area | Confidence | Basis |
|---|---|---|
| Transaction hash and visible transaction structure | High for the explorer record reviewed | Public Bitcoin ledger / Blockchain.com Explorer |
| Block number and displayed block date | High for the explorer record reviewed | Public Bitcoin ledger / Blockchain.com Explorer |
| Connection to the Colonial Pipeline investigation | Source-reported | DOJ announcement and supporting affidavit |
| Real-world identity or control of every address | Not independently established here | Requires corroborating off-chain evidence |
| Ownership of downstream outputs | Not established solely by transaction graph | Requires additional evidence and careful clustering |

## Conclusion

The case illustrates how open-source blockchain analysis can complement public cybercrime and financial-crime reporting. A transaction hash provides a durable technical pivot, while government reporting supplies the investigative context. A defensible intelligence product keeps those evidence types separate, makes the method reproducible, and communicates uncertainty explicitly.

## Tools used

- **Chainalysis:** blockchain intelligence platform used during the investigation to support tracing and analysis of relevant Bitcoin activity.
- **Mempool.space:** public Bitcoin explorer used to inspect transaction and block data and review UTXO activity.
- **Blockchain.com Explorer:** additional public transaction reference.

See [Methodology](methodology.md) for the workflow and [References and evidence register](references.md) for source links.

## Disclaimer

This is an independent educational portfolio analysis based on public sources. It is not an official DOJ/FBI product and does not claim to reproduce confidential investigative methods or records. The inclusion of an address or transaction does not imply that every associated wallet controller has been identified.
