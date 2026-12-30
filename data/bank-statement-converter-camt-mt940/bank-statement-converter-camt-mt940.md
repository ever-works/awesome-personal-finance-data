## Overview

A web converter for European bank statement files. It turns CAMT.053 and MT940 into CSV, Excel, OFX or QIF, so that personal finance programs without support for these formats can import them. The files are read in the browser and are not uploaded.

## Features

- Input: CAMT.053 (XML) and MT940 (.sta)
- Output: CSV, Excel, OFX 1.0.2, OFX 2.1.1 and QIF
- Checks that opening balance plus transactions equals the closing balance
- Tested in December 2026 with invented data in Beancount 3.2.3, Actual Budget 26.12.0, GnuCash 5.18, HomeBank 5.10.4 and KMyMoney 5.2
- Known limits: Actual Budget rejects the QIF file, use OFX or CSV there; Beancount's example OFX importer can stop at umlauts in OFX 1.0.2, use OFX 2.1.1 or CSV there

## Pricing

One file at a time is free, without sign-up. Saving several files together needs a one-time key for €19 plus tax. Not open source.

## Links

- OFX and QIF: <https://bankdatei.pitufo-holdings.de/en/camt-mt940-to-ofx-qif/>
- CSV and Excel: <https://bankdatei.pitufo-holdings.de/en/camt-mt940-to-excel/>
