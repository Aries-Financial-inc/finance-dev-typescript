# OCOPayload

## Example Usage

```typescript
import { OCOPayload } from "@ariesdotcom/finance-dev/models";

let value: OCOPayload = {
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

## Fields

| Field                                                                                                                                                      | Type                                                                                                                                                       | Required                                                                                                                                                   | Description                                                                                                                                                | Example                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ~~`accountId`~~                                                                                                                                            | *string*                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                         | :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.<br/><br/>Legacy alias for `tradingAccountId`. |                                                                                                                                                            |
| `tradingAccountId`                                                                                                                                         | *string*                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                         | Trading account to place the orders in. Required unless `accountId` is sent.                                                                               | ACC123456                                                                                                                                                  |
| `clientId`                                                                                                                                                 | *string*                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                         | N/A                                                                                                                                                        |                                                                                                                                                            |
| `orders`                                                                                                                                                   | [models.AdvancedOrder](../models/advanced-order.md)[]                                                                                                      | :heavy_check_mark:                                                                                                                                         | Exactly two sibling orders. The first fill on either cancels the other.                                                                                    |                                                                                                                                                            |