## Solidity Events 

Solidity events are interfaces with EVM logging functionality. Each event type is defined and emitted by the keyword `emit` (or without it in early compiler versions). It can be read by anyone off-chain. 

Michelson doesn't have any analog for logging and that's why Ligo doesn't support events.

## Continue & Break

Solidity may stop executing some loop circle by `continue` or break loop by `break` at all. 

Ligo (as Michelson) are functional languages that have a difficult relationship with loops. So it only can execute loops without interruption. 

Read more: https://ligolang.org/docs/language-basics/loops/#for-loop

## Inline assembler

Inline assembly can be used for some low-level computations. Michelson doesn't have any analog for such a feature.

## Self recursion

