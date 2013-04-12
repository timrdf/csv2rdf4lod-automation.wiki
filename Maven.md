The csv2rdf4lod.jar is available via maven from https://orion.tw.rpi.edu/artifactory

Your `pom.xml` should contain:

```
  <repositories>
    <repository>
      <id>twc</id>
      <url>https://orion.tw.rpi.edu/artifactory/libs-release</url>
      <releases><enabled>true</enabled></releases>
      <snapshots><enabled>false</enabled></snapshots>
    </repository>
    <repository>
      <id>twc-snapshots</id>
      <url>https://orion.tw.rpi.edu/artifactory/libs-snapshot</url>
      <releases><enabled>false</enabled></releases>
      <snapshots><enabled>true</enabled></snapshots>
    </repository>
  </repositories>
...
  <dependencies>
...
    <dependency>
    	<groupId>edu.rpi.tw</groupId>
    	<artifactId>csv2rdf4lod-java</artifactId>
    	<version>1.4-SNAPSHOT</version>
    	<scope>runtime</scope>
    </dependency>
  </dependencies>
```