## Solidity Events 

Solidity events are interfaces with EVM logging functionality. Each event type is defined and emitted by the keyword `emit` (or without it in early compiler versions). It can be read by anyone off-chain. 

Michelson doesn't have any analog for logging and that's why Ligo doesn't support events.

## Continue & Break

Solidity may stop executing some loop circle by `continue` or break loop by `break` at all. 

Ligo (as Michelson) are functional languages that have a difficult relationship with loops. So it only can execute loops without interruption. 

Read more: https://ligolang.org/docs/language-basics/loops/#for-loop

## Inline assembler

Inline assembly can be used for some low-level computations. Michelson doesn't have any analog for such a feature.

## Self recursion & function calls

Ligo only allows calling functions defined above. That's why it is impossible for the function to call itself or any method below. 

## Name length for types

We empirically found that Ligo fails with long names. There is a related [issue](https://gitlab.com/ligolang/ligo/issues/145) on Ligo Gitlab But seems Michelson doesn't have any [limits](https://gitlab.com/tezos/tezos/-/blob/master/docs/_extensions/michelsonlexer.py) for that.

## Number types

Solidity support a variety of types (up tо 256 bits) meanwhile Ligo(and Michelson) has only two: `nat` and `int`(63 bits). That's why some numbers may not fit into cell.

## Hash functions

Solidity supports the following cryptographic functions: `sha256`, `keccak256`, `ripemd160`, `sha3`, `ecrecover`.

Meanwhile, Ligo only supports sha256, sha512, blake2b and crypto_check. 