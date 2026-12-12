# OTOPayload

## Example Usage

```typescript
import { OTOPayload } from "@ariesdotcom/finance-dev/models";

let value: OTOPayload = {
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

## Fields

| Field                                                                                                                                                                 | Type                                                                                                                                                                  | Required                                                                                                                                                              | Description                                                                                                                                                           | Example                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ~~`accountId`~~                                                                                                                                                       | *string*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                    | :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.<br/><br/>Legacy alias for `tradingAccountId`.    |                                                                                                                                                                       |
| `tradingAccountId`                                                                                                                                                    | *string*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                    | Trading account to place the orders in. Required unless `accountId` is sent.                                                                                          | ACC123456                                                                                                                                                             |
| `clientId`                                                                                                                                                            | *string*                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                    | N/A                                                                                                                                                                   |                                                                                                                                                                       |
| `parent`                                                                                                                                                              | [models.AdvancedOrder](../models/advanced-order.md)                                                                                                                   | :heavy_check_mark:                                                                                                                                                    | One fully specified order inside an advanced order. Nothing is inherited from the parent or entry: every order carries its own symbol, side, quantity and instrument. |                                                                                                                                                                       |
| `children`                                                                                                                                                            | [models.AdvancedOrder](../models/advanced-order.md)[]                                                                                                                 | :heavy_check_mark:                                                                                                                                                    | Exactly one child, released when the parent fills completely.                                                                                                         |                                                                                                                                                                       |