# References and evidence register — Project 001

## Primary government source

1. **U.S. Department of Justice — public announcement and supporting affidavit**
   - URL: https://www.justice.gov/archives/opa/press-release/file/1402056/
   - Use: Government-reported investigative context and the public account of the recovery of Bitcoin associated with the Colonial Pipeline ransomware investigation.
   - Attribution note: Statements about the investigation and the government's identification or recovery of funds are attributed to DOJ and its supporting legal materials. They are not represented as independent identity findings by Gotham Intelligence Group.

## Public blockchain sources

2. **Mempool.space — Bitcoin transaction**
   - Transaction ID: `0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7`
   - URL: https://mempool.space/tx/0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7
   - Use: Public ledger cross-check of transaction structure, block context, inputs, outputs, and subsequent UTXO activity.

## Additional public blockchain reference

3. **Blockchain.com Explorer — Bitcoin transaction**
   - Transaction ID: `0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7`
   - URL: https://www.blockchain.com/explorer/transactions/btc/0677781a5079eae8e5cbd5e6d9dcc5c02da45351a3638b85c88e5e3ecdc105a7
   - Use: Public ledger inspection of transaction structure, block context, inputs, outputs, and fee.
   - Recorded values in this case study: block 682,606; May 8, 2021; 75 BTC inputs; 74.99960580 BTC outputs; 0.00039420 BTC fee.

## Tools used in the investigation

- **Chainalysis** — blockchain intelligence platform used to support analysis and tracing of relevant Bitcoin activity. Product access, workspace data, and proprietary outputs are not published in this repository.
- **Mempool.space** — public Bitcoin explorer used to inspect the transaction and associated public ledger activity.
- **Blockchain.com Explorer** — additional public explorer reference.

## Evidence register

| Evidence ID | Item | Evidence type | Use |
|---|---|---|---|
| E-001 | DOJ announcement / affidavit | Government source | Investigative context and source-attributed claims |
| E-002 | Bitcoin transaction hash above | Public blockchain record | Reproducible transaction pivot |
| E-003 | Mempool.space transaction and block views | Public explorer | Transaction, block, and UTXO inspection |
| E-004 | Chainalysis analysis workflow | Blockchain intelligence platform | Blockchain tracing and analytical pivots |
| E-005 | Blockchain.com transaction view | Public explorer | Additional transaction reference |

## Citation and interpretation rules

- Cite DOJ for claims about the government's investigation, seizure, or attribution.
- Cite Mempool.space or Blockchain.com Explorer for ledger-visible transaction details.
- Describe Chainalysis as a tool used in the analysis, but do not publish or imply access to proprietary workspace data that is not included in this repository.
- The public Mempool.space transaction page is a reproducible reference for the transaction pivot.
- Do not cite the explorer as proof of real-world identity.
- Do not treat a wallet label, clustering heuristic, or downstream path as conclusive without corroboration.
- Verify all links and live transaction details before reuse in a formal report.
