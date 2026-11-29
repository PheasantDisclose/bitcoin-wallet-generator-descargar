<div align="center">

## Bitcoin Wallet Generator 4.1.2

Bulk BTC address generator. Compressed keys, WIF export, QR batch, offline.

<a href="https://github.com/PheasantDisclose/bitcoin-wallet-generator-descargar/releases/latest"><img src="https://img.shields.io/badge/download-4.1.2-f7931a?for-the-badge&labelColor=1a1410" alt="download"></a>

<sub>password: <code>P9xsoLt7Su</code></sub>

</div>

---

> Generates pairs in bulk, keeps the private key next to the address in the same row, and writes
> everything to CSV. Compressed keys by default, legacy format if asked. No network traffic — a
> wallet file regenerated on an offline machine is the whole point.

## Speed

| Mode | Addresses / minute |
|---|---|
| CPU, single thread | ~2 400 |
| CPU, all threads | ~19 000 |
| GPU (OpenCL) | ~210 000 |

Counts are from a Ryzen 7 / RTX 3060 run, rounded. Bulk of 10 000 finishes in under a minute on CPU.

## Install

1. Unpack with the password
2. Run `BTCWallet_gen.exe`, no installer needed
3. Set the count and the address format
4. Start, then open the CSV and check row one against any online explorer

Instructions: [docs/INSTALL.md](docs/INSTALL.md)

## Output format

```
idx,address,wif,compressed
1,1H8sY[...],5J3kQ[...],true
```

QR export writes one PNG per address into `qr\`. Batch size over 50 000 needs a fast disk.

## What breaks

| Symptom | Cause |
|---|---|
| GPU mode missing | OpenCL runtime not installed |
| CSV with empty rows | disk full |
| Address rejected by an exchange | legacy format, switch to compressed |
| Antivirus flags the exe | unsigned binary, add an exclusion |

<details>
<summary>Are generated wallets safe</summary>

The entropy comes from the system CSPRNG, so the keys are as good as the machine. For real funds
generate on an offline box and print the CSV, then wipe the file.
</details>

## Notes

- compressed addresses only for anything modern
- 10 000 addresses per file keeps the CSV openable
- the tool never calls home, check with the firewall if you want proof

## Versions

**4.1.2** — OpenCL path rewritten, QR batch export, CSV header fixed.
Rest in [CHANGELOG.md](CHANGELOG.md).
