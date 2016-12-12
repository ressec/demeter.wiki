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

* **CI_DEPLOY_USERNAME** _(you can allow to display the value in the logs)_
* **CI_DEPLOY_PASSWORD** _(DO NOT allow to display the value in the logs)_

### Step #4 - Travis YAML file

Here is an example of a minimal Travis YAML file:

    sudo:
      false

    language: 
      java
    
    jdk:
      oraclejdk7

    before_deploy:
      - mvn package
      - zip -r ${TRAVIS_TAG}.zip target/*.jar

    after_success:
      - echo "<settings><servers><server><id>nexus-snapshots</id><username>\${CLI_DEPLOY_USERNAME}</username> <password>\${CLI_DEPLOY_PASSWORD}</password></server></servers></settings>" > ~/settings.xml
      - if [ -z ${TRAVIS_TAG} ]; then mvn deploy -DskipTests --settings ~/settings.xml; fi

    deploy:
      provider: releases
      api_key: 
        secure: XyLxQcS14znfXS6Lylf2YrPkqpCOi13xHLLGB0yhGn5uoqfzbel0gvD/5mhCz12yOnsGZSJIP91WkJM6enjgto+FPYP994Pjvuuqn2hrMFqPDpEcdclB5es6TvJQd2wPj4FzkiBxEeootujF8I7jiMCoLJSl9Xp4peQbsM8s/jo=
      file: ${TRAVIS_TAG}.zip
      on:
        repo: ressec/demeter
        tags: true
        all_branches: true