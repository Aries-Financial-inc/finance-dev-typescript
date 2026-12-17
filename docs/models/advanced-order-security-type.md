# AdvancedOrderSecurityType

Defaults to `OPT` for an OSI symbol and `CS` otherwise.

## Example Usage

```typescript
import { AdvancedOrderSecurityType } from "@ariesdotcom/finance-dev/models";

let value: AdvancedOrderSecurityType = "OPT";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"CS" | "OPT" | Unrecognized<string>
```