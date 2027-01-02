## Builder Track Weekly Report — Week 3

**Name:** Nguyen Nhat Ha Anh (Aliz)

**Week Ending:** 01-03-2027

### Courses Completed

- Finished all remaining Beginner dApp tutorials:
  - [Create Fungible Token](https://docs.nervos.org/docs/dapp/create-token) (devnet + testnet)
  - [Create DOB](https://docs.nervos.org/docs/dapp/create-dob) (testnet)
  - [Build a Simple Lock](https://docs.nervos.org/docs/dapp/simple-lock) (devnet)
- [CKB Academy](https://academy.ckb.dev/courses): completed **Getting Started With NFTs** (all 6 chapters)

![CKB Academy NFT course completed](screenshots/week3-academy-nft.png)

### Key Learnings

**Tokens (xUDT)**
- xUDT is a type script, not a token contract. Each token cell stores the amount (16 bytes) in its data, and xUDT only checks that total outputs never exceed total inputs, unless the issuer's lock is present in the inputs, which allows minting
- The token ID (type script args) is the issuer's 32-byte lock hash followed by 4 flag bytes (`00000000` = no extension scripts). Different issuers therefore create different tokens, which is why my devnet and testnet tokens have different args
- A token balance is the sum of all token cells owned, not a single account balance like ERC-20. Two transfers to the same receiver created two separate cells (249,983 + 17 = 250,000)
- I predicted each token cell would need 146 CKB: 61 (cell + lock) + 69 (xUDT type script: 32 + 1 + 36-byte args) + 16 (amount). Querying the devnet RPC (`get_cells`) confirmed exactly 146 CKB

**DOBs (Spore)**
- CKB L1 has two NFT standards: CoTA compresses many NFTs into a 32-byte Sparse Merkle Tree root per user for very low fees (content stays off-chain), while Spore stores the full content on-chain in one cell per NFT, at 1 CKB per byte, refundable if burned
- My 12,246-byte image took a 12,407 CKB Spore cell (the extra ~161 CKB covers the cell, lock, the Spore type script with a 32-byte Spore ID, and the content-type)
- A cell with data but no type script can be spent like plain CKB: my week-2 message cell (77 CKB) was consumed as an input to fund the DOB, so that message is no longer live
- Fees scale with transaction size: the DOB transaction (~12 KB) cost 0.00013207 CKB, about 28x more than a simple transfer

**Lock scripts (Simple Lock)**
- A lock script is just a program that returns 0 to allow spending. My hash lock reads the preimage from the witness, hashes it with blake2b and compares it to the hash stored in args; a mismatch returns error 11 and the whole transaction is rejected atomically (no cells are consumed)
- The JS lock's args are 67 bytes: a 2-byte header (`0000`) + the hash-lock code hash (32 bytes) + hash type `04` (`data2`) + the 32-byte blake2b hash of the preimage. The outer `code_hash` (with `hash_type: type`) points to ckb-js-vm, which then runs `hash-lock.bc`
- CKB scripts work like templates: code is deployed once in a cell and referenced via `cell_deps`, and each lock is the same code with different args. Changing the preimage only changed the last 32 bytes of args, producing a new address without redeploying
- Unlike a signature, the preimage becomes public once revealed, so a hash lock proves knowledge of a secret rather than ownership (the change sent back to the same hash lock becomes unsafe)

### Practical Progress

**Tooling**
- Installed pnpm, Rust and `ckb-debugger` v1.1.2 (fixed two build errors, see Challenges)

![ckb-debugger installed](screenshots/week3-ckb-debugger.png)

**Create Fungible Token**
- Devnet: issued 1,000,000 tokens and transferred a total of 250,000 to another account in two transactions (`0x4821bc96…488b71`, `0xe919bebd…db6a4b`)
- Testnet: issued 1,000,000 tokens ([issue tx](https://testnet.explorer.nervos.org/transaction/0xbc37de843d5290631e8b2e41e098fa4d126596c6c1bbee4f6df1d8e0bb6bccdf)) and transferred 250,000 to my second wallet ([transfer tx](https://testnet.explorer.nervos.org/transaction/0xbf6fb538763efec2a70a6a3dcb7242787087e1030c4e7d86585bc63a9d337f5f))
  - Token args: `0x3e761faf…5581d00000000`
  - Final holders: 250,000 (wallet 2) and 750,000 (wallet 1)

![Token holders on devnet](screenshots/week3-token-devnet.png)

![Token holders on testnet](screenshots/week3-token-testnet-query.png)

**Create DOB**
- Converted a photo from HEIC to a 200px JPEG (12,246 bytes) with `sips`, then minted it as a Spore DOB on testnet and read it back from the chain ([tx](https://testnet.explorer.nervos.org/transaction/0xec5fd06306e753aa0d8217624624f0745dfa15fbd876b50ca1f3abb10a8eec57))
  - Predicted ~12,350–12,400 CKB; the explorer showed **12,407 CKB**

![DOB read back from chain](screenshots/week3-dob.png)

![DOB transaction on explorer](screenshots/week3-dob-explorer.png)

**Build a Simple Lock**
- Built the TypeScript hash-lock contract to `dist/hash-lock.bc` and deployed it to devnet (deploy tx `0xaa1dcbf9…67bec`)
- Created a hash-lock address from my own preimage `aliz-ckb-week3` and deposited 300 CKB (tx `0x14e558c8…9fb524`)
- Wrong preimage → rejected with **error 11**, original cells stayed live
- Correct preimage → **committed**, transferred 99 CKB (tx `0xf2779e84…bdfc787`)

![Hash-lock build](screenshots/week3-lock-build.png)

![Hash-lock deploy](screenshots/week3-lock-deploy.png)

![Lock script with my preimage hash](screenshots/week3-lock-script.png)

![300 CKB deposited](screenshots/week3-lock-deposit.png)

![Wrong preimage: error 11](screenshots/week3-lock-wrong.png)

![Correct preimage: committed](screenshots/week3-lock-correct.png)

### Challenges

- `cargo install ckb-debugger` failed with a linker `tapi error` (`unknown architecture arm64e.x1-macos`): my Command Line Tools shipped a newer macOS 27 SDK than the linker supports. I fixed it by pointing `SDKROOT` to the macOS 26 SDK
- The next build failed with `Could not find protoc`, fixed with `brew install protobuf`
- `pnpm install` in the Simple Lock project stopped with `ERR_PNPM_IGNORED_BUILDS` (esbuild, secp256k1, unrs-resolver), fixed by approving them with `pnpm approve-builds`
- The DOB example hardcodes `image/jpeg`, so I had to convert my HEIC photo to a small JPEG first. "Check Spore Content" also returned "cell not found" until the transaction was committed

![SDK linker error](screenshots/week3-error-sdk.png)

![Missing protoc error](screenshots/week3-error-protoc.png)

### Environment

- macOS, Node.js v22.24.0, OffCKB 0.5.1
- pnpm v12.31.0, Rust/cargo, ckb-debugger 1.1.2, protobuf (Homebrew)

### Next Week

- CKB Academy: CKB Basic Practical Operation
- CCC Playground examples
- Build a Simple Lock on testnet
- Remaining CKB Academy community courses (L1 Developer Course theory, Dapps Workshop, Cryptape articles)

### Resources

- Tutorial source code: [docs.nervos.org/examples/dApp](https://github.com/nervosnetwork/docs.nervos.org/tree/develop/examples/dApp) (`xudt`, `create-dob`, `simple-lock`)
- Hash-lock contract I built and deployed: [`contracts/hash-lock/src/index.ts`](https://github.com/nervosnetwork/docs.nervos.org/blob/develop/examples/dApp/simple-lock/contracts/hash-lock/src/index.ts)
- [CKB Testnet Explorer](https://testnet.explorer.nervos.org) and [Testnet Faucet](https://faucet.nervos.org)
