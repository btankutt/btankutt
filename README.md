# Barış Ekrem Tankut

I'm a network and systems specialist in İzmir, Türkiye. My work spans network hardware, access control and end-user support. I also build automated research workflows for time-series data.

## Raspberry Pi RFID Access Control

What should a door controller record when it denies a card? This single-door Python project checks a card's permissions and time window, then stores the decision and its reason in SQLite. A FastAPI interface lets an operator review access events.

You can follow two cases without a card reader: a registered card is granted access, and an unknown card is denied.

[Open the project](https://github.com/btankutt/rpi-rfid-access-control) · [See both test cases](https://github.com/btankutt/rpi-rfid-access-control/blob/c4ddca851d122eab33e06f4989b364e2ece146a0/tests/test_main.py#L149) · [Türkçe kılavuz](https://github.com/btankutt/rpi-rfid-access-control/blob/main/README.tr.md)

## SMC Pine Suite

Four standalone Pine Script v6 indicators for TradingView. Start with Volume Profile Plus to see how traded volume is distributed across price levels within a session.

[Browse the indicators](https://github.com/btankutt/smc-pine-suite/tree/main/indicators) · [See an annotated BTC chart](https://github.com/btankutt/smc-pine-suite/blob/main/indicators/01-smc-toolkit/screenshots/btc-4h-bos-example.png) · [Explore Volume Profile Plus](https://github.com/btankutt/smc-pine-suite/tree/main/indicators/02-volume-profile-plus) · [Türkçe kılavuz](https://github.com/btankutt/smc-pine-suite/blob/main/README.tr.md)

## BTC/USD time-series experiments

How much does the training window change a forecast? This Python project fits Prophet and ARIMA to 30, 60, 90 and 120 days of historical data. The stored JSON shows each model's result for each window, and a GitHub Actions workflow automates the forecasting step.

[Open the project](https://github.com/btankutt/bitcoin_pred) · [Inspect a historical example](https://github.com/btankutt/bitcoin_pred/blob/main/prediction/2026_07_16_predictions.json) · [See the workflow](https://github.com/btankutt/bitcoin_pred/blob/main/.github/workflows/predict.yml)
