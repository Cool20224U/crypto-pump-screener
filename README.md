# crypto-pump-screener

Streamlit dashboard that scans the top ~300 coins (via ccxt) for early pump signals. It combines relative volume, futures momentum and social-activity spikes into a pump score, and shows the results in tabs: live strong signals, partial signals and hot movers. Desktop notifications and a signal history file are included.

## Run

```bash
pip install -r requirements.txt
streamlit run crypto_pump_screener.py
```

## Risk notice

- Educational and research tool only. Not financial advice.
- Signals are not guarantees. Pump-and-dump style moves are extremely volatile; you can lose all the money you put in.
- Use paper trading / watch-only first. Never trade money you cannot afford to lose.
- Never commit API keys or secrets to this repository.
- Crypto activity in the UAE is regulated by VARA (Dubai) and the SCA (federal). Check the rules that apply to you.

Licensed under MIT, see LICENSE.
