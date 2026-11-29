# Install

## Need

- Windows 10 22H2 / 11, x64
- GPU mode: vendor OpenCL runtime (NVIDIA, AMD or Intel)
- free space for the CSV and the QR folder

## Run

1. Unpack with the README password
2. Start `BTCWallet_gen.exe` — no setup, portable
3. Format: compressed, count: 1000 for a first test
4. <kbd>Start</kbd>, then open `out\wallets.csv`
5. Paste the first address into an explorer and compare with the row

## GPU

1. Install the OpenCL runtime of the card vendor
2. Restart the tool, the backend list now offers `opencl`
3. Pick the device, keep the work size at auto

## CSV

Header: `idx,address,wif,compressed`. One row per pair, nothing is deduplicated — check for repeats
when merging two runs.

## Problems

- No GPU entry: OpenCL runtime missing
- Empty rows: disk full
- Exchange rejects an address: legacy format, regenerate compressed
- SmartScreen: More info → Run anyway
