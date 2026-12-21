# MizanKöprü

<p align="center">
  <img src=".github/kapak.gif" alt="Budget 77.0 million euro to actual 71.0, step by step: price, mix, volume and FX. Synthetic data" width="100%">
</p>

<p align="center"><b>Closes the month for a group of companies: reads messy trial balances, converts currencies, runs 24 controls and explains the budget gap.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-0b2545" alt="license: PolyForm Noncommercial"></a>
  <a href="src/"><img src="https://img.shields.io/badge/Python-3-3776AB" alt="Python: 3"></a>
  <a href="#try-the-demo"><img src="https://img.shields.io/badge/demo-synthetic%20data-2e7d32" alt="demo: synthetic data"></a>
</p>

<p align="center">
  <a href="#try-the-demo">Try the demo</a> · <a href="#the-question-it-answers">The question it answers</a> · <a href="#how-it-works">How it works</a> · <a href="https://flyerfukas.github.io/demo/mizankopru/index.html">Live demo</a> · <a href="README.tr.md">Türkçe</a>
</p>


## The question it answers

The demo group sells in lira and reports in euro. For the same year, its Turkish company looks like this:

| | Change against budget |
|---|---|
| Units sold | −12.1% |
| Revenue in lira | +2.1% |
| Revenue in euro | −11.2% |

The local manager says the budget was met. Head office says it was missed. MizanKöprü splits the gap into price, mix, volume and exchange rate, so both sides can see where the money went.

![Revenue bridge for the demo group: price adds 6.8M, volume takes 6.9M, the exchange rate takes 5.8M](docs/pano.png)

## Try the demo

```bash
git clone https://github.com/FlyerFukas/trial-balance-bridge.git
cd trial-balance-bridge
pip install pandas numpy openpyxl xlsxwriter pyyaml xlrd anthropic
cp yapilandirma/sirketler.ornek.yaml yapilandirma/sirketler.yaml
python src/boru.py --veri-uret --zeka-kapali
```

It generates four fictional companies, closes their year in under a minute, and writes `cikti/pano.html` and an Excel consolidation pack. No API key is needed.

The generator hides 14 errors in the data, such as duplicate entries, a missing month and split approvals. It writes the answers to a file the engine does not read. The engine catches all 14.

## How it works

```mermaid
flowchart LR
  A[Trial balances<br>Excel and CSV] --> B[One schema]
  B --> C[Group chart<br>of accounts]
  C --> D[Currency<br>translation, IAS 21]
  D --> E[24 controls]
  D --> F[Budget bridge]
  E --> G[Dashboard<br>and Excel pack]
  F --> G
```

Accounts that cannot be mapped go to a suspense line instead of being dropped, and critical findings block the sign-off. An optional AI step suggests mappings; with `--zeka-kapali` it stays off.

## What is open here

This is the core engine with synthetic data. The newer modules, including the public company report reader and the insolvency models, stay private. Screens and detailed docs are in Turkish.

## Licence

Source-available. Free for personal use, study and research under [PolyForm Noncommercial 1.0.0](LICENSE). Commercial use needs a licence, see [COMMERCIAL.md](COMMERCIAL.md).
