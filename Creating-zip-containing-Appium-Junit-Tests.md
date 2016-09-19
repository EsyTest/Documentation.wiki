# How to create Appium Test Zip
The appium test package uploaded to EsyTest should be in a .zip file. We will demonstrate how to create a .zip file containing junit test scripts along with the dependencies.

First, you need to create a **Maven** project.
After you have created a new **Maven** Product. Do the following:

* Modify ```pom.xml``` of your maven project to set packaging as a JAR file.
   
```
<groupId>com.esyzip</groupId>
<artifactId>esytest-appium-android</artifactId>
<version>1.0-SNAPSHOT</version>
<packaging>jar</packaging>
```

* Modify ```pom.xml``` to use ```maven-jar-plugin``` to build your tests into a JAR file.

   Move the test code into ```src/test``` of the project.
The following code will build your test code (anything in the directory ```src/test```) into a jar file
```
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <version>2.6</version>
  <executions>
    <execution>
      <goals>
        <goal>test-jar</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

* Modify ```pom.xml``` to use ```maven-dependency-plugin``` to build dependencies as JAR files.

   The following code will copy your dependencies into ```dependency-jars``` directory
```   
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-dependency-plugin</artifactId>
  <version>2.10</version>
  <executions>
    <execution>
      <id>copy-dependencies</id>
      <phase>package</phase>
      <goals>
        <goal>copy-dependencies</goal>
      </goals>
      <configuration>
        <outputDirectory>${project.build.directory}/dependency-jars/</outputDirectory>
      </configuration>
    </execution>
  </executions>
</plugin>
```

* Add the XML assembly code to ```src/main/assembly/zip.xml```

   Create a ```assembly``` folder in ```src/main``` directory(if it does not exist).

   Create a new file ``zip.xml`` in the ```src/main/assembly```.
   Add following XML code to the file. This code XML is an assembly definition, that when configured, instructs Maven to build a .zip file containing everything in the root of your build output directory and the ```dependency-jars``` directory
```
<assembly
    xmlns="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.0 http://maven.apache.org/xsd/assembly-1.1.0.xsd">
  <id>zip</id>
  <formats>
    <format>zip</format>
  </formats>
  <includeBaseDirectory>false</includeBaseDirectory>
  <fileSets>
    <fileSet>
      <directory>${project.build.directory}</directory>
      <outputDirectory>./</outputDirectory>
      <includes>
        <include>*.jar</include>
      </includes>
    </fileSet>
    <fileSet>
      <directory>${project.build.directory}</directory>
      <outputDirectory>./</outputDirectory>
      <includes>
        <include>/dependency-jars/</include>
      </includes>
    </fileSet>
  </fileSets>
</assembly>
```

* Modify ```pom.xml``` to use ```maven-assembly-plugin``` to package tests and all dependencies into a single .zip file.

   The following code uses assembly present in ```src/main/assembly/zip.xml``` to create a .zip named ```finalzip-with-dependencies.zip``` in the build output directory every time **mvn package** is run

```
<plugin>
  <artifactId>maven-assembly-plugin</artifactId>
  <version>2.5.4</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>single</goal>
      </goals>
      <configuration>
        <finalName>finalzip-with-dependencies</finalName>
        <appendAssemblyId>false</appendAssemblyId>
        <descriptors>
          <descriptor>src/main/assembly/zip.xml</descriptor>
        </descriptors>
      </configuration>
    </execution>
  </executions>
</plugin>
```

* Almost there, just build and verify

```
$ mvn clean install --DskipTests=true
$ tree target

|— esytest-appium-android-1.0-SNAPSHOT.jar (this is the JAR containing everything built from the ```./src/main``` directory)
|— esytest-appium-android-1.0-SNAPSHOT-tests.jar (this is the JAR containing everything built from the ```./src/test``` directory)
|— finalzip-with-dependencies.zip (this .zip file contains all of the items)
`— dependency-jars  (this is the directory that contains all of your dependencies, built as JAR files)
      |— com.xyz-dependency.bar-4.1.jar
      |— com.wow-dependency-1.0.jar
      |— runner-time-2.7.jar
      |— log4j-1.2.14.jar
      |— (and so on...)