
To configure Anemone as a dependency, you usually have to change your project files or add it to the classpath in your IDE.  
One of the best ways, along with [Gradle](https://gradle.org/) is to use [Maven](https://maven.apache.org/). You can depend on Anemone in your project as follows:

<div align="left">
  
  
  <div align="left">
    <img align="left" src="https://imgur.com/5jGhUJp.png" alt="Maven Feather" width="20%"/>
    <p align="justify">Add the following to your Project Object Model:</p>
  </div>
  <pre lang="xml">

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.2.4</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <createDependencyReducedPom>false</createDependencyReducedPom>
                        </configuration>
                    </execution>
                </executions>
                <configuration>
                    <relocations>
                        <relocation>
                            <pattern>io.github.bluelhf.anemone</pattern>
                            <shadedPattern>(YOUR PACKAGE NAME).anemone</shadedPattern>
                        </relocation>
                    </relocations>
                </configuration>
            </plugin>
        </plugins>
    </build>

    <repositories>
        <repository>
            <id>anemone-repo</id>
            <url>https://raw.githubusercontent.com/bluelhf/Anemone/mvn-repo/</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>io.github.bluelhf</groupId>
            <artifactId>Anemone</artifactId>
            <version>(INSERT VERSION)</version>
        </dependency>
    </dependencies>

  </pre>

</div>

[logo]: https://imgur.com/5jGhUJp.png