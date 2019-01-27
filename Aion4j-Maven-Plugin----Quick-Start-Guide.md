Aion4j Maven Plugin provides end to end development support for AVM based java smart contract. It support development on both embedded AVM and remote Aion kernel. 

### Pre-requisites
1. Java 10 and above
2. Maven 3.5.4 and above

### 1. Create AVM java project
The fastest way to create a AVM project is using a maven archetype - [avm-archetype](https://github.com/satran004/avm-archetype).

Run the following maven command to create an AVM project. 

```
$> mvn archetype:generate -DarchetypeGroupId=org.aion4j -DarchetypeArtifactId=avm-archetype -DarchetypeVersion=0.2
```
Follow the instruction to enter groupId, artifactId and package information to generate the project.

The generated project has a sample java contract file.

### 2. Edit pom.xml

Open pom.xml file in the generated project and change aion4j maven plugin version to the latest release version. Please refer to [aion4j maven plugin](https://github.com/satran004/aion4j-maven-plugin) project page for the latest release version.

```
<properties>
  ...
   <aion4j.plugin.version>0.1</aion4j.plugin.version>
  ...
</properties>
``` 
### 3. Initialize and copy required AVM libraries
By default, the plugin will copy required avm jars to the lib folder under the project directory. But you can also point to a different avm lib folder by changing the aion4j plugin configuration in pom.xml if you want to use a different version of AVM. But for now, let's use the default avm version bundled in the plugin.

```
$> mvn initialize
```
### 4. Build the project

```
$> mvn clean install
```
Note: During build, the plugin checks for apis which are not allowed in the java smart contract and shows the error accordingly.

## Using Embedded AVM

### 1. Deploy your first AVM smart contract in an embedded AVM

```
$> mvn aion4j:deploy
```
Note: The deployer address is taken from the "&lt;localDefaultAddress&gt;" property in the plugin configuration section in pom.xml. You can also pass the deployer address as "-Daddress=a0xxxxx" in the above command. 
To make the deployment process easier, by default, the plugin creates an account for the deployer if it is not there and allocate some balance to it.

AVM storage path: The plugin creates the storage folder for AVM under $project_dir/target/storage folder. This folder is deleted every time "mvn clean" is executed. If you don't want to delete the storage folder during "clean" phase or you want to use it for multiple projects, you can configure it through "&lt;storagePath&gt;" property in the plugin configuration. 

The plugin stores the last deployed address of the dapp jar in a config file under storage folder. So you don't need to provide contract address during method call.

### 2. Call a method in the smart contract
The archetype generated project comes with a sample java smart contract. To invoke "greet" method in the sample contract, run the aion4j:call maven goal.

```
$> mvn aion4j:call -Dmethod=greet -Dargs="-T AVM"
```
The output should be something similar:

[INFO] ****************  Method call result  ****************

[INFO] Data       : Hello AVM

[INFO] Energy used: 66414

[INFO] *********************************************************

The aion4j:call goal syntax is as below:

```
$> mvn aion4j:call -Dmethod=<method_name> -Dargs="<arg_type> <arg_value> <arg_type> <arg_value> ..."
```
Note: You can also optionally pass -Daddress=<address> if you don't want to use the "localDefaultAddress" mentioned in the plugin configuration in pom.xml.

The supported arg_types are

```
-I int
-J long
-S short
-C char
-F float
-D double
-B byte
-Z boolean
-A Address
-T String
```

### 3. Get the balance
To get the balance of the default address.

```
$> mvn aion4j:get-balance
```
You can pass -Daddress property to get balance of another account.
Example:
```
$> mvn aion4j:get-balance -Daddress=<address>
```

## Using Aion Kernel (AVM Testnet)
For remote deployment support, there is a separate &lt;profile&gt; section in the pom.xml with profile id "remote". So to trigger aion4j goals for remote Aion kernel, you need to pass "-Premote"  in the maven command.

The aion4j maven goals takes information like web3rpc.url, address from one of the below in the following order
* -D properties in maven command.  
Example:
```
mvn aion4j:deploy -Dweb3rpc.url=http://host:port -Daddress=ax000000
```
* Through environment variables. Example: 

```
export web3rpc.url=http://<host>:<port>
export address=a0xxxxxxxx
```
### 1. To unlock the account and deploy, run

```
$> mvn aion4j:deploy -Dweb3rpc.url=http://host:port -Daddress=ax00000 -Dpassword=<password>
```

You can also unlock the account explicitely and then deploy 
```
$> mvn aion4j:unlock -Dweb3rpc.url=http://host:port -Daddress=ax00000
$> mvn aion4j:deploy -Dweb3rpc.url=http://host:port -Daddress=ax00000
```
Note: Make sure the above account has sufficient balance for deployment.
















