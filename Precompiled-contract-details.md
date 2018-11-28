## Kernel Support version: v0.3.2 or later version
### Blake2bHash - [AIP006](https://github.com/aionnetwork/AIP/issues/8)
Allow the user to have blake2bhash inside the solidity contract
```
    function blake2b256(...) public returns (bytes32);

```

### TransactionHash - [AIP007](https://github.com/aionnetwork/AIP/issues/10)
Allow the user get the transactionhash inside the solidity contract
```
    function transactionhash() public returns (bytes32);

```

### EDVerify - [APB-46](https://github.com/aionnetwork/aion_fastvm/pull/24)
Allow the user to verify the message by giving the public key of the signer and the signature.
the signature in the aion network is a 64-bytes, therefore, the user needs to split it into 2 parts then
execute this function. the return will be the publicKey if the verify success. otherwise return all-0's address.
```
    function edverify(bytes32 verifyHash, bytes32 publicKey, bytes32 sig1, bytes32 sig2) returns (address)
```