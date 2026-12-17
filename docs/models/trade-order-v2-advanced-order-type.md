# TradeOrderV2AdvancedOrderType

Kind of advanced-order list the order was placed in.
- `OCO` — One-cancels-other siblings.
- `BRACKET` — Entry with a profit target and/or stop loss.
- `OTO` — Parent whose fill releases its children.
- `OTOCO` — Parent whose fill releases a one-cancels-other group.

Omitted for ordinary orders.

## Example Usage

```typescript
import { TradeOrderV2AdvancedOrderType } from "@ariesdotcom/finance-dev/models";

let value: TradeOrderV2AdvancedOrderType = "OTO";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"OCO" | "BRACKET" | "OTO" | "OTOCO" | Unrecognized<string>
```