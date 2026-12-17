# Payload


## Supported Types

### `models.OCOPayload`

```typescript
const value: models.OCOPayload = {
  tradingAccountId: "ACC123456",
  orders: [
    {
      symbol: "AAPL",
      side: "BUY_TO_COVER",
      type: "STOP",
      qty: "100",
      price: "150.00",
      stopPrice: "140.00",
      timeInForce: "AT_THE_CLOSE",
      strikePrice: "150.00",
      maturity: "2026-12-18",
    },
  ],
};
```

### `models.OTOPayload`

```typescript
const value: models.OTOPayload = {
  tradingAccountId: "ACC123456",
  parent: {
    symbol: "AAPL",
    side: "BUY",
    type: "MARKET",
    qty: "100",
    price: "150.00",
    stopPrice: "140.00",
    timeInForce: "ATC",
    strikePrice: "150.00",
    maturity: "2026-12-18",
  },
  children: [
    {
      symbol: "AAPL",
      side: "SELL",
      type: "STOP_LIMIT",
      qty: "100",
      price: "150.00",
      stopPrice: "140.00",
      timeInForce: "EXTENDED_HOURS",
      strikePrice: "150.00",
      maturity: "2026-12-18",
    },
  ],
};
```

### `models.OTOCOPayload`

```typescript
const value: models.OTOCOPayload = {
  tradingAccountId: "ACC123456",
  parent: {
    symbol: "AAPL",
    side: "BUY",
    type: "MARKET",
    qty: "100",
    price: "150.00",
    stopPrice: "140.00",
    timeInForce: "ATC",
    strikePrice: "150.00",
    maturity: "2026-12-18",
  },
  children: [],
};
```

### `models.BracketPayload`

```typescript
const value: models.BracketPayload = {
  tradingAccountId: "ACC123456",
  entry: {
    symbol: "AAPL",
    side: "SELL_SHORT",
    type: "STOP_LIMIT",
    qty: "100",
    price: "150.00",
    stopPrice: "140.00",
    timeInForce: "AT_THE_CLOSE",
    strikePrice: "150.00",
    maturity: "2026-12-18",
  },
  profitTarget: {
    symbol: "AAPL",
    side: "BUY_TO_COVER",
    type: "MARKET",
    qty: "100",
    price: "150.00",
    stopPrice: "140.00",
    timeInForce: "AT_THE_OPENING",
    strikePrice: "150.00",
    maturity: "2026-12-18",
  },
  stopLoss: {
    symbol: "AAPL",
    side: "BUY",
    type: "STOP_LIMIT",
    qty: "100",
    price: "150.00",
    stopPrice: "140.00",
    timeInForce: "GTC",
    strikePrice: "150.00",
    maturity: "2026-12-18",
  },
};
```

