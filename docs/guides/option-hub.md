# Option Hub (option chains, OI and strategy pages)

[Option Hub](https://github.com/MrChartist/india-s-best-option-hub) is a separate Mr. Chartist project: a browser terminal for Indian options, with option chains, OI, volatility, charts and a strategy builder. It can read its data from the Bridge, so you log in to your broker once, here, and use it there too.

## Connect

1. Connect a broker in the Bridge ([accounts.md](accounts.md)). Option Hub refuses the Bridge's demo prices, so demo mode is not enough.
2. Start Option Hub on the same computer and open **Broker settings**.
3. In the **API Bridge** card, click **Connect**. The address `http://127.0.0.1:4300` is already filled in.

No key is needed on the same computer. If your Bridge asks for one, make a read-only key and paste it into the card:

```bash
npm run bridge -- keys create --label option-hub --scope read
```

## What it uses

Option Hub only reads. It never sends an order through the Bridge.

| Option Hub shows | Bridge call |
|---|---|
| Connection check | `GET /v1/health`, `GET /v1/ltp` |
| Expiry dates | `GET /v1/expiries` |
| Option chain, one expiry or several | `GET /v1/optionchain` |
| Index prices and India VIX | `GET /v1/quotes`, WebSocket `/v1/stream` |
| Charts | `GET /v1/history` |

Every read carries `backup=false`, so only your own broker answers. Answers the Bridge marks as stale are shown there as last saved, with their real time.

## If it does not connect

- **Demo mode**: connect a broker in the Bridge, then try again.
- **Session has ended**: log in to the broker again in the Bridge.
- **Slow option chains**: every tool shares the broker's request limits. See [rate-limits.md](rate-limits.md).

What works and what does not is listed in [Option Hub's own guide](https://github.com/MrChartist/india-s-best-option-hub/blob/main/docs/API-BRIDGE.md). The two projects have separate licences: read Option Hub's before you use it for anything other than personal use.
