Unlike Ethereum, Tezos has much lower level system for calling foreign contracts. Rationale for that is whole other topic. Problem here is that you can't have your return values like you do in Ethereum. Following Solidity code:
```solidity
// granted `token` is a foreign contract
uint b = token.balance(user_address);
```
has no direct translation to LIGO whatsoever.
This can't be done:
```pascal
(* incorrect code *)
const b : nat = transaction(unit, 0tez, Tezos.get_entrypoint("%GetBalance", token))"
```
because `transaction` is always returning an `operation`, a special Michelson command. And it cannot be issued immediately. You have to issue a `transaction` to another contract and have a callback waiting for answer prepared beforehand. Because actual foreign contract call is executed after your current contract ends execution.

So to subscribe to another contract response in LIGO one would:
```pascal
(* declare a callback *)
function getBalanceCallback (const self : state; const balance_ : nat) : (list(operation) * state) is
block {
    (* here you execute your code dependent on value returned by foreign contract *)
} with ((nil: list(operation)), self);

const op : operation = transaction((sender, Tezos.self("%GetBalanceCallback")), 0tez, Tezos.get_entrypoint("%GetBalance", token));

(* return `list [op]` as a first return value of your contract to actually execute the call to foreign contract *)
```

Luckily for you we generate a stub for this specific case, which is also registered and placed in a Router. So all for you is left to do is to take a code operating on a return value and move it into that stub. It may also require a little rewrite to fit into that transaction-operation-return system, but it is up to you to figure it out.


