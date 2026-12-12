# PlaceAdvancedOrdResponse

The fields present depend on `type`: `orders` for OCO, `parent` and `children` for OTO and OTOCO, `entry`, `profitTarget` and `stopLoss` for BRACKET. `success` reflects the parent or entry; for OCO it is `true` only when no sibling was rejected.

## Example Usage

```typescript
import { PlaceAdvancedOrdResponse } from "@ariesdotcom/finance-dev/models";

let value: PlaceAdvancedOrdResponse = {
  success: false,
  listId: "<id>",
  orders: [
    {
      clOrdId: "<id>",
      status: "PENDING_NEW",
    },
  ],
  parent: {
    clOrdId: "<id>",
    status: "PENDING_NEW",
  },
  children: [
    {
      clOrdId: "<id>",
      status: "PENDING_NEW",
    },
  ],
  entry: {
    clOrdId: "<id>",
    status: "PENDING_NEW",
  },
  profitTarget: {
    clOrdId: "<id>",
    status: "PENDING_NEW",
  },
  stopLoss: {
    clOrdId: "<id>",
    status: "PENDING_NEW",
  },
};
```

## Fields

| Field                                                                                                                                         | Type                                                                                                                                          | Required                                                                                                                                      | Description                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `success`                                                                                                                                     | *boolean*                                                                                                                                     | :heavy_check_mark:                                                                                                                            | N/A                                                                                                                                           |
| `listId`                                                                                                                                      | *string*                                                                                                                                      | :heavy_check_mark:                                                                                                                            | Broker list ID shared by every order in the advanced order.                                                                                   |
| `text`                                                                                                                                        | *string*                                                                                                                                      | :heavy_minus_sign:                                                                                                                            | N/A                                                                                                                                           |
| `orders`                                                                                                                                      | [models.AdvancedOrdResult](../models/advanced-ord-result.md)[]                                                                                | :heavy_minus_sign:                                                                                                                            | OCO only. One result per sibling, in request order.                                                                                           |
| `parent`                                                                                                                                      | [models.AdvancedOrdResult](../models/advanced-ord-result.md)                                                                                  | :heavy_minus_sign:                                                                                                                            | Placement result for one order. A held child usually has only `clOrdId` and zero quantities: it gets an execution report when it is released. |
| `children`                                                                                                                                    | [models.AdvancedOrdResult](../models/advanced-ord-result.md)[]                                                                                | :heavy_minus_sign:                                                                                                                            | OTO and OTOCO only. One result per child, in request order.                                                                                   |
| `entry`                                                                                                                                       | [models.AdvancedOrdResult](../models/advanced-ord-result.md)                                                                                  | :heavy_minus_sign:                                                                                                                            | Placement result for one order. A held child usually has only `clOrdId` and zero quantities: it gets an execution report when it is released. |
| `profitTarget`                                                                                                                                | [models.AdvancedOrdResult](../models/advanced-ord-result.md)                                                                                  | :heavy_minus_sign:                                                                                                                            | Placement result for one order. A held child usually has only `clOrdId` and zero quantities: it gets an execution report when it is released. |
| `stopLoss`                                                                                                                                    | [models.AdvancedOrdResult](../models/advanced-ord-result.md)                                                                                  | :heavy_minus_sign:                                                                                                                            | Placement result for one order. A held child usually has only `clOrdId` and zero quantities: it gets an execution report when it is released. |