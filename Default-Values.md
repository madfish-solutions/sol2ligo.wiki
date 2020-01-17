```
boolean: false - False
string: "" - 
int: 0 - 0
uint: 0 - 0n
enum: the first element of the enum - enum[NAME_OF_FIRST_KEY] (if enum represented as map)
address: ("tz1ZZZZZZZZZZZZZZZZZZZZZZZZZZZZNkiRg": address)
mapping: empty mapping - (map end: map(key_type, value_type))
struct: a struct where all members are set to initial values - the same
array dynamically-sized: [] - (map end: map(nat, value_type))
fixed-sized: an array of the fixed size where all elements are set to initial values - (map end: map(nat, value_type))
```

## Address
We chose to go with `tz1ZZZZZZZZZZZZZZZZZZZZZZZZZZZZNkiRg` since it is superultra computationally difficult to find private key for public key corresponding to hash producing this address. We would go with all 'Z' for that matter, but Tezos addresses should be checksummed, therefore a suffix has to be present.

To generate such an address [bs58check](https://www.npmjs.com/package/bs58check) npm package can be used like so:
1. Come up with an address with allowed characters (KLMNPQRSTUVWXYZabcdefghi)_(?)_ or numbers
2. Remove checksum validation from `decode` function
3. Encode resulting bytes to get address with checksum