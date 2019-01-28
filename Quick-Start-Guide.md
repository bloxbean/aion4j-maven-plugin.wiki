Aion4j Maven Plugin provides end to end development support for AVM based smart contract in java. It supports development on both embedded AVM and remote Aion kernel. 

### Pre-requisites
1. Java 10 and above
2. Maven 3.5.4 and above

### 1. Create AVM java project
The fastest way to create a AVM project is using a maven archetype - [avm-archetype](https://github.com/satran004/avm-archetype).

Run the following maven command to create an AVM project. 

```
$> mvn archetype:generate -DarchetypeGroupId=org.aion4j -DarchetypeArtifactId=avm-archetype -DarchetypeVersion=0.3
```
Follow the instruction to enter groupId, artifactId and package information to generate the project.
The generated project has a sample HelloAVM contract.

### 2. Edit pom.xml

Edit pom.xml file in the generated project and change &lt;aion4j.maven.plugin&gt; version to the latest release version. Please refer to [aion4j maven plugin](https://github.com/satran004/aion4j-maven-plugin) project page for the latest release version.
```
<properties>
  ...
   <aion4j.plugin.version>0.2</aion4j.plugin.version>
  ...
</properties>
``` 
### 3. Initialize and copy required AVM libraries
```
$> mvn initialize
```
### 4. Build the project
```
$> mvn clean install
```
## Using Embedded AVM

### 1. Deploy your first AVM smart contract in an embedded AVM

```
$> mvn aion4j:deploy
```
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

### 3. Get the balance
To get the balance of the default address.

```
$> mvn aion4j:get-balance
```
