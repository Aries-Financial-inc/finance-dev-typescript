# PlaceAdvancedOrdRequest

`type` selects the shape of `payload`.

## Example Usage

```typescript
import { PlaceAdvancedOrdRequest } from "@ariesdotcom/finance-dev/models";

let value: PlaceAdvancedOrdRequest = {
  type: "OTOCO",
  payload: {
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
  },
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `type`                                                                             | [models.PlaceAdvancedOrdRequestType](../models/place-advanced-ord-request-type.md) | :heavy_check_mark:                                                                 | N/A                                                                                |
| `payload`                                                                          | *models.Payload*                                                                   | :heavy_check_mark:                                                                 | N/A                                                                                |