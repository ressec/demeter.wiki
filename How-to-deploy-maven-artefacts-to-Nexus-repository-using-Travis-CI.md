The purpose of this article is to provide a detailed procedure explaining how to deploy project artefacts (snapshots & releases) to a **Nexus** Maven repository using the **Travis** CI platform.

We suppose in this article that you already have a Nexus repository set up and available.

Step #1 - POM File / Distribution Management

In your project pom file, ensure that you have injected the following distribution management block of code:

>
<distributionManagement>
   <!-- Publish the releases here -->
   <repository>
      <id>nexus-releases</id>
      <name>nexus-releases</name>
      <url>http://83.153.27.91:9086/nexus/content/repositories/releases/</url>
   </repository>
		
   <!-- Publish the snapshots here -->
   <snapshotRepository>
      <id>nexus-snapshots</id>
      <name>nexus-snapshots</name>
      <url>http://83.153.27.91:9086/nexus/content/repositories/snapshots/</url>
   </snapshotRepository>
</distributionManagement>