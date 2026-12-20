## Builder Track Weekly Report — Week 1

**Name:** Nguyen Nhat Ha Anh (Aliz)

**Week Ending:** 12-20-2026

### Courses Completed

- Read the CKB intro docs: [Nervos Blockchain](https://docs.nervos.org/docs/ckb-fundamentals/nervos-blockchain), [How CKB Works](https://docs.nervos.org/docs/getting-started/how-ckb-works), [Quick Start](https://docs.nervos.org/docs/getting-started/quick-start)

### Key Learnings

- The Nervos blockchain (CKB) is Layer 1, prioritising security and decentralisation; scalability is left to Layer 2
- 1 CKB = 1 byte of on-chain storage, and CKB is also used to pay transaction fees
- Each cell needs at least 61 CKB, because the cell itself (capacity + lock script) takes up 61 bytes
- Cell Model: cells can't be edited in place. To update a cell's data, a transaction consumes the old cell and creates a new one with the updated information
- Every script has 3 fields: `code_hash`, `hash_type` and `args`
- There are 2 types of scripts: the Lock Script (required) controls who owns the cell, and the Type Script (optional) defines the rules for how the cell can be created or changed
- Since each transaction only touches its own cells, multiple CKB-VM instances can run scripts in parallel
- Script execution is measured in cycles (similar to gas on Ethereum). If the total cycles in a block exceed the max block cycles, the block is rejected

### Practical Progress

- **Set up a local devnet** with OffCKB on macOS
- Checked the pre-funded devnet accounts with `offckb accounts`
- Created a TypeScript project with `offckb create` (ckb-js-vm template)
- **Built and deployed a hello-world contract** to devnet
  - tx hash: `0xc89af88e6b45cd0922e364cc2ebef8a3d764cca26c2c516350ea95f60c5f881c`

![Setting up OffCKB and running the devnet](screenshots/setup-devnet.png)

![hello-world deployed](screenshots/deploy-hello-world.png)

### Challenges

- Shifting my mental model from the account model (EVM) to the Cell Model took some time. I had to get used to the idea that state is never updated in place, but replaced by consuming old cells and creating new ones
- To understand how lock scripts actually work, I had to go back and learn more about hashing and digital signatures (private/public keys), e.g. how `args` stores the hash of the owner's public key and how the signature is verified

### Environment

- macOS, Node.js v22.24.0
- OffCKB 0.5.1, CKB devnet node 0.208.0

### Next Week

- Read Intro to Script and the Cell / Script pages in Core Structures
- CKB Academy: CKB Basic Theoretical Knowledge
- Create testnet wallets, claim CKB from the faucet, and try a transfer
