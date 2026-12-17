# BracketPayload

## Example Usage

```typescript
import { BracketPayload } from "@ariesdotcom/finance-dev/models";

let value: BracketPayload = {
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

## Fields

| Field                                                                                                                                                                 | Type                                                                                                                                                                  | Required                                                                                                                                                              | Description                                                                                                                                                           | Example                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ~~`accountId`~~                                                                                                                                                       | *string*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                    | :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.<br/><br/>Legacy alias for `tradingAccountId`.    |                                                                                                                                                                       |
| `tradingAccountId`                                                                                                                                                    | *string*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                    | Trading account to place the orders in. Required unless `accountId` is sent.                                                                                          | ACC123456                                                                                                                                                             |
| `clientId`                                                                                                                                                            | *string*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                    | N/A                                                                                                                                                                   |                                                                                                                                                                       |
| `entry`                                                                                                                                                               | [models.AdvancedOrder](../models/advanced-order.md)                                                                                                                   | :heavy_check_mark:                                                                                                                                                    | One fully specified order inside an advanced order. Nothing is inherited from the parent or entry: every order carries its own symbol, side, quantity and instrument. |                                                                                                                                                                       |
| `profitTarget`                                                                                                                                                        | [models.AdvancedOrder](../models/advanced-order.md)                                                                                                                   | :heavy_check_mark:                                                                                                                                                    | One fully specified order inside an advanced order. Nothing is inherited from the parent or entry: every order carries its own symbol, side, quantity and instrument. |                                                                                                                                                                       |
| `stopLoss`                                                                                                                                                            | [models.AdvancedOrder](../models/advanced-order.md)                                                                                                                   | :heavy_check_mark:                                                                                                                                                    | One fully specified order inside an advanced order. Nothing is inherited from the parent or entry: every order carries its own symbol, side, quantity and instrument. |                                                                                                                                                                       |