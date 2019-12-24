There are some specific variables and functions in Solidity and Ligo that are commonly used for smart contract development. The list of such Solidity entities can be found in the appropriate [article](https://solidity.readthedocs.io/en/v0.5.3/units-and-global-variables.html?highlight=global). And current page discuss their counterparts in Ligo.  

# Ether Units
Ether and Tez have different precision. The smallest part of Ethereum is wei, 1ether == 1e18wei, meanwhile, the smallest part of Tez is mutez, 1tez = 1e6mutez. So the compiler use following convention:

```
szabo == 1mutez
finney = 1_000mutez
ether = 1_000_000mutez
```

# Time Variables

In the solidity time is calculated based on the assumption that 1 second sequels 1. Then for Ligo the logic is the  same.

```
1 == 1 seconds
1 minutes == 60
1 hours == 3600
1 days == 86400
1 weeks == 604800
```

# Globally Available Variables

# Mathematical and Cryptographic Functions

# Address Related