The purpose of this article is to provide a detailed procedure explaining how to deploy project artefacts (snapshots & releases) to a **Nexus** Maven repository using the **Travis** CI platform.

### Note(s):

We suppose in this article that you already have a **Nexus** repository set up and available.

### Step #1 - POM File / Distribution Management section

In your project pom file, ensure that you have injected the following block of code:

	<distributionManagement>
	
		<!-- Publish the releases here -->
		<repository>
			<id>nexus-releases</id>
			<name>nexus-releases</name>
			<url>http://<IP_ADDRESS>:<PORT_NUMBER>/nexus/content/repositories/releases/</url>
		</repository>
		
		<!-- Publish the snapshots here -->
		<snapshotRepository>
			<id>nexus-snapshots</id>
			<name>nexus-snapshots</name>
			<url>http://<IP_ADDRESS>:<PORT_NUMBER>/nexus/content/repositories/snapshots/</url>
		</snapshotRepository>
		
	</distributionManagement>

### Step #2 - POM File / Repositories section

In your project pom file, ensure that you have injected the following block of code:

	<repositories>
	
		<repository>
			<id>nexus-snapshots</id>
			<url>http://<IP_ADDRESS>:<PORT_NUMBER>/nexus/content/groups/public-snapshots</url>
			<releases>
				<enabled>false</enabled>
				<updatePolicy>always</updatePolicy>
				<checksumPolicy>warn</checksumPolicy>
			</releases>
			<snapshots>
				<enabled>true</enabled>
				<updatePolicy>never</updatePolicy>
				<checksumPolicy>fail</checksumPolicy>
			</snapshots>
		</repository>
	
		<repository>
			<id>nexus-releases</id>
			<releases>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
				<checksumPolicy>fail</checksumPolicy>
			</releases>
			<snapshots>
				<enabled>false</enabled>
				<updatePolicy>always</updatePolicy>
				<checksumPolicy>warn</checksumPolicy>
			</snapshots>
			<url>http://<IP_ADDRESS>:<PORT_NUMBER>/nexus/content/groups/public</url>
		</repository>
	
	</repositories>

### Step #3 - Declare the environment variables (user & password) in Travis.

Go to your **Travis** account settings page and create two environment variables such as:

URL to **Travis** settings is something like that: https://travis-ci.org/ressec/demeter/settings

* **CI_DEPLOY_USERNAME** (you can allow to display the value in the logs)
* **CI_DEPLOY_PASSWORD** (DO NOT allow to display the value in the logs)