The following features are currently in testing phase and supported in version **0.4.5-beta1** and above.

### 1. Client side transaction signing with private key

Benefit :
This feature helps developer to deploy smart contract on a Aion kernel without account management feature. 

Example: Hosted node services like Nodesmith.

This should be the preferred way as private key never leaves developer's machine.

#### How to set private key ?
Similar to other properties like "address" or "web3rpc.url", private key can be set by any of the following ways >

* **As an environment variable "**pk**" (Preferred approach. One-time setup)**
```
On Linux / MacOS
$> export pk=0x5e444d8bf64f9f6d9022cd245341e69d8b51af793367df3894 ...

On Windows
C:> set pk=0x5e444d8bf64f9f6d9022cd245341e69d8b51af793367df3894.....
```
When using this option, you don't need to pass private key through command-line. 

Example: 
To deploy 
```
$> mvn aion4j:deploy -Premote
```

* **As a system property through **-Dpk** option through mvn command-line**

```
$> mvn aion4j:deploy -Dpk=0x5e444d8bf64f9f6d9022cd245341e69d8b51af793367df3894 ...  -Premote
```

The txn signing through private key is supported for the following goals in remote mode 
* aion4j:deploy
* aion4j:contract-txn
* aion4j:transfer

### 2. Property auto-fill with result cache for remote kernel
In case of embedded AVM, the maven plugin stores the last contract deploy address in file-system. So developer doesn't need to manually enter contract address while invoking goals like aion4j:call. 

The same feature is now supported for remote kernel. In case of remote kernel, maven plugin stores  transaction hash of last deployment, last contract deployment address, last transaction hash for other goals.

The value of these properties are automatically fetched from cache by different maven goals. This is a big usability enhancement where developer doesn't need to repeatably provide properties like contract, txHash. The tool automatically picks the latest value of these properties.

So to deploy and test a smart contract on remote kernel with client side signing and auto-fill feature using result cache, here is  a sample flow

_**Assumption:**_ You have already set private key as an environment variable. web3 rpc endpoint has already been set in pom.xml or through environment variable.

```
$> mvn clean install

$> mvn aion4j:deploy -Premote        //It stores the txHash in the result cache 

$> mvn aion4j:get-receipt -Premote   //If deployment is successful, it gets the contract address and stores in the  result cache
                                    //You may need to run it multiple times to get the details till the transaction is mined

$> mvn aion4j:contract-txn -Dmethod=sayHello -Premote   //Get the recent contract address from cache and post the transaction. 
                                                        //On successful completion, store the txHash in the cache as last txn hash

$> mvn aion4j:get-receipt -Premote    //Get the tx hash stored in the previous step and get the detail

$> mvn aion4j:call -Dmethod=greet -Dargs="-T AVM" -Premote 

$> mvn clean     //Reset / clean the result cache
```

Note: You can still optionally pass -Dcontract or -DtxHash if you want to override the default value in the cache.


