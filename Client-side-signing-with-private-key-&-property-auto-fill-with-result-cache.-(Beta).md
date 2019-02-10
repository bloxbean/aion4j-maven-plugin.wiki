The following features are currently in testing phase and supported in version **0.4.5-beta1** and above.

### 1. Client side transaction signing with private key

Benefit :
This feature helps developers to deploy smart contract on a Aion kernel without account management feature. Example: Hosted node services like Nodesmith.
This also should be the preferred way of transaction signing as private key never leaves developer's machine.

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

The txn signing through private key is supported for following goals in remote mode
* aion4j:deploy
* aion4j:contract-txn
* aion4j:transfer



