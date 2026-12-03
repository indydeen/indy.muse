# indy.muse — 12 Words from 64 Hex Entropy (Offline BIP39)

A single-file offline tool that turns 64 hex characters into BIP39 mnemonic words.

## What it does

- **Input:** 64 hex characters (256 bits). A `0x` prefix is fine; spaces and newlines are ignored. At least 32 hex characters are needed for 12 words.
- **Output:** 12 words (128 bits of entropy + a 4-bit checksum), plus the full 24 words when all 64 hex characters are given.
- **Two ways to get the 12 words:** use the first 32 hex characters directly, or SHA-256 the whole input first and take the first 32 of the hash.
- **Buttons:** Generate 12 words, Random 64 hex (secure random), Copy 12/24 words, Clear.
- **Self-test on load:** 32 zeros → `abandon` × 11 + `about`, so you can see the checksum logic works.

## Fully offline

One HTML file, no dependencies, no network calls, no trackers. The 2048-word BIP39 English wordlist and a pure-JS SHA-256 are embedded in the page. It works from `file://` with no internet. Nothing you paste ever leaves your browser.

## Use it

- Online: https://indydeen.github.io/indy.muse
- Offline: download `index.html`, save it, and open it in any browser.

## Security

- Client-side only. The words are generated in your browser and never sent anywhere.
- Verify the wordlist is the standard BIP39 English list before trusting output for real funds.
- Never share your words with anyone. Anyone with the words controls the wallet.
- Important: the 12 words are a *different key* from the raw seed. BIP39 turns the words into a new key, so these words will **not** restore a wallet made from the raw 64-hex seed. Keep the raw seed as the backup for that wallet.
