| **FEATURE**                                | **pass parse**                                               | **pass translate**                                 | **tezos support**                |
| ------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------- | -------------------------------- |
| **Preprocessor**                           |                                                              |                                                    |                                  |
| Version                                    | yes                                                          | yes                                                | no                               |
| Experimental                               | yes (ignored)                                                | yes                                                | no                               |
| ABIEncoderV2                               | yes (ignored)                                                | yes                                                | no                               |
| Import                                     | yes (inlined)                                                | yes                                                | no                               |
| **Type support**                           |                                                              |                                                    |                                  |
| bool                                       | yes                                                          | yes                                                | yes                              |
| int                                        | yes                                                          | yes                                                | partially (capacity is not correct) |
| uint                                       | yes                                                          | yes                                                | partially (capacity is not correct) |
| string                                     | yes                                                          | yes                                                | yes                              |
| bytes                                      | yes                                                          | yes                                                | yes                              |
| bytes0 .. bytes32                          | yes                                                          | yes                                                | partially (capacity is not checked) |
| address                                    | yes                                                          | yes                                                | partially (capacity is not checked) |
| array                                      | yes                                                          | yes                                                | partially (we use maps, because delete can make holes) |
| struct                                     | yes                                                          | yes                                                | partially (records, nested has bugs) |
| tuple                                      | yes                                                          | yes                                                | yes                              |
| map                                        | yes                                                          | yes                                                | partially (nested has bugs)      |
| **Expressions**                            |                                                              |                                                    |                                  |
| *Const*                                    |                                                              |                                                    |                                  |
| bool                                       | yes                                                          | yes                                                | yes                              |
| int                                        | yes                                                          | yes                                                | yes                              |
| uint                                       | yes                                                          | yes                                                | yes (proper nat const)           |
| string                                     | yes                                                          | yes                                                | yes                              |
| *Global variables*                         |                                                              |                                                    |                                  |
| `TBD see related issue`                    |                                                              |                                                    |                                  |
| *Unary operators*                          |                                                              |                                                    |                                  |
| `!` `-` `a++` `a--` `++a` `--a`            | yes                                                          | partially (-uint is vulnerability and will throw)  | yes (need check fo all types)    |
| *Arithmetic binary operators*              |                                                              |                                                    |                                  |
| `=`                                        | yes                                                          | yes                                                | partially (different types are not always supported)    |
| `+` `-` `*` `/` `%`                        | yes                                                          | yes                                                | yes (need check fo all types)    |
| `==` `!=`                                  | yes                                                          | yes                                                | partially (different types are not always supported)    |
| `<` `<=` `>` `>=`                          | yes                                                          | yes                                                | partially (bytes not supported)  |
| `<<` `>>`                                  | yes                                                          | yes                                                | yes (only last LIGO builds)      |
| `**`                                       | yes                                                          | no (TBD emulation)                                 | no (not available in Michelson)  |
| *Array operators*                          |                                                              |                                                    |                                  |
| `a[b]`                                     | yes                                                          | yes                                                | partially (some accesses are not fully supported. Need recheck) |
| `a.b`                                      | yes                                                          | partially (TBD bug with structs)                   | yes                              |
| `delete a[b]`                              | yes                                                          | yes                                                | yes                              |
| *Other operators*                          |                                                              |                                                    |                                  |
| Type cast                                  | yes                                                          | partially                                          | partially                        |
| `new`                                      | yes                                                          | partially                                          | yes                              |
| **Statements**                             |                                                              |                                                    |                                  |
| variable declaration with type             | yes                                                          | yes                                                | yes                              |
| variable declaration with type with assigned value| yes                                                   | yes                                                | yes                              |
| variable declaration no type with assigned value  | yes                                                   | yes                                                | yes                              |
| multiple variable declaration no type with assigned value  | yes                                          | partially (TBD holes are not supported yet)        | yes                              |
| Comments                                   | yes (ignored TBD fix)                                        | yes                                                | yes                              |
| Function call                              | yes                                                          | yes                                                | yes                              |
| Function call (pure)                       | yes                                                          | yes                                                | yes                              |
| Function call (library no using)           | yes                                                          | yes                                                | no (we emulate)                  |
| Function call (library with using)         | yes                                                          | no                                                 | no (we emulate)                  |
| **Declaration statements**                 |                                                              |                                                    |                                  |
| function declaration                       | yes                                                          | yes                                                | yes                              |
| contract declaration                       | yes                                                          | yes                                                | no (we emulate with router)      |
| contract inheritance                       | yes                                                          | yes                                                | no (we emulate)                  |
| contract inheritance with constructor call | yes                                                          | yes                                                | no (we emulate)                  |
| struct declaration                         | yes                                                          | yes                                                | yes                              |
| struct/contract field declaration          | yes                                                          | yes                                                | yes                              |
| pure                                       | yes                                                          | yes                                                | yes                              |
| view                                       | yes                                                          | no (TBD)                                           | yes                              |
| internal                                   | yes                                                          | yes                                                | yes                              |
| private                                    | yes                                                          | yes                                                | yes                              |
| library declaration                        | yes                                                          | yes                                                | no (emulated with inline)        |
| using library                              | yes                                                          | no (TBD)                                           | no (emulated with inline)        |
| **Money transfer and calls**               |                                                              |                                                    |                                  |
| send                                       | yes                                                          | partially                                          | partially (can't check result)   |
| transfer                                   | yes                                                          | partially                                          | partially (can't check result)   |
| smart contract call                        | yes                                                          | yes                                                | partially (difficult to get result)   |
| smart contract call with money transfer    | yes                                                          | no (TBD)                                           | partially (difficult to get result)   |
| **Deployment**                             |                                                              |                                                    |                                  |
| call constructor on deploy                 | yes                                                          | yes                                                | no (you need call manually)      |
| **API**                                    |                                                              |                                                    |                                  |
| *hash functions*                           |                                                              |                                                    |                                  |
| `TBD see related ticket`                   |                                                              |                                                    |                                  |


