# AdvancedOrderTimeInForce

Option orders accept only `DAY` and `GTC`.

## Example Usage

```typescript
import { AdvancedOrderTimeInForce } from "@ariesdotcom/finance-dev/models";

let value: AdvancedOrderTimeInForce = "FOK";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"DAY" | "GTC" | "IOC" | "FOK" | "EXTENDED_HOURS" | "AT_THE_OPENING" | "AT_THE_CLOSE" | "ATO" | "ATC" | "EXT" | Unrecognized<string>
```