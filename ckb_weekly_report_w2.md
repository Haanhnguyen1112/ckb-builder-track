## Builder Track Weekly Report — Week 2

**Name:** Nguyen Nhat Ha Anh (Aliz)

**Week Ending:** 12-27-2026

### Courses Completed

- Read [Intro to Script](https://docs.nervos.org/docs/script/intro-to-script) and the Core Structures pages: [Cell](https://docs.nervos.org/docs/tech-explanation/cell), [Capacity](https://docs.nervos.org/docs/tech-explanation/capacity), [Lock Script](https://docs.nervos.org/docs/tech-explanation/lock-script), [Type Script](https://docs.nervos.org/docs/tech-explanation/type-script)
- [CKB Academy](https://academy.ckb.dev/courses): completed **CKB Basic Theoretical Knowledge** (all 9 chapters)
- Beginner dApp tutorials: [Transfer CKB](https://docs.nervos.org/docs/dapp/transfer-ckb) (devnet + testnet) and [Store Data on Cell](https://docs.nervos.org/docs/dapp/store-data-on-cell) (testnet)

![CKB Academy completed](screenshots/week2-academy.png)

### Key Learnings

- Scripts run inside CKB-VM. Returning 0 means success; any non-zero value means failure, and the whole transaction is rejected
- Not every script runs: lock scripts of output cells are not executed, while lock scripts of inputs and type scripts of both inputs and outputs are. Scripts also run by group, so inputs sharing the same lock are verified once
- Script code isn't stored in the script itself: it lives in the data of another cell, which the transaction references in `cell_deps`. Dep cells are only read, not consumed
- `hash_type` decides how `code_hash` finds that code: `data`/`data1` match the hash of the code itself (immutable), while `type` matches the hash of the dep cell's type script (upgradeable)
- The minimum cell is 61 CKB because the lock itself is a script: capacity (8 bytes) + lock `code_hash` (32) + `hash_type` (1) + `args` (20). Capacity is stored in shannons (1 CKB = 100,000,000 shannons)
- To unlock a cell, the owner puts a signature in the witness, and the lock script checks it against `args`. I verified this on devnet: blake160(pubkey) of account #18 equals its lock args (`0x9ba28269…94a4`)
- A CKB address is just an encoded form of the lock script (`code_hash` + `hash_type` + `args`)

### Practical Progress

**Testnet wallets**
- Generated two testnet private keys locally and claimed 100,000 test CKB from the [faucet](https://faucet.nervos.org)

**Transfer CKB**
- Devnet: transferred 100 CKB between two pre-funded accounts (tx `0x911aab55…083d7d`)
- Testnet: transferred 100 CKB between my two wallets ([tx](https://testnet.explorer.nervos.org/transaction/0x7bc20c9f211b074906de575d654b5dd4edbe411e64d5aa26b9be4d18a68433c0))
  - The transaction consumed my single 100,000 CKB cell and created two new ones: 100 CKB for the receiver and 99,899.99999535 CKB as change
  - The actual fee was only 0.00000465 CKB (465 shannons), although the app displayed "0.001 CKB", because fees depend on transaction size

![Transfer on devnet](screenshots/week2-transfer-devnet.png)

![Transfer on testnet](screenshots/week2-transfer-testnet.png)

**Store Data on Cell**
- Stored the message `hello from Aliz!` on testnet and read it back from the chain ([tx](https://testnet.explorer.nervos.org/transaction/0x96f98374f7d64ba0ca18fee3706ea633d76e6307f6049c16bb28e213dbccd6ee))
  - Before sending, I predicted the cell would need 61 + 16 = 77 CKB (16-byte message). The explorer confirmed the output cell holds exactly **77 CKB**
  - The input of this transaction was the change cell from my previous transfer, which shows how cells are consumed and replaced in a chain of transactions
  - Fee: 0.00000481 CKB, slightly higher than the transfer because the transaction carries extra data

![Message stored and read back](screenshots/week2-store-data.png)

![Store data transaction on explorer](screenshots/week2-store-data-explorer.png)

**Verifying the default lock**

![blake160 check](screenshots/week2-blake160-check.png)

### Challenges

- When I switched from the devnet app to the testnet app, I started the testnet version in a new terminal tab while the devnet server was still running. Port 1234 was already taken, so Parcel started the testnet app on a random port (`localhost:59297`), while the page I had open on `localhost:1234` was still the devnet app. I fixed it by stopping the devnet server (Ctrl+C) and restarting the app with `npm run start:testnet`, so only one app runs at a time. I then confirmed I was on testnet because my wallet showed 0 CKB before claiming from the faucet, instead of the large pre-funded devnet balance
- Understanding `hash_type` took a while: I had to learn that script code lives in a dep cell, and that `type` points to the hash of that cell's type script (a "label") rather than the code itself

### Environment

- macOS, Node.js v22.24.0, OffCKB 0.5.1
- Cloned the official [docs.nervos.org](https://github.com/nervosnetwork/docs.nervos.org) repo for the tutorial code (`examples/dApp/`)

### Next Week

- Remaining Beginner tutorials: Create Fungible Token, Create DOB, Build a Simple Lock
- CKB Academy: CKB Basic Practical Operation
- Try the CCC Playground
