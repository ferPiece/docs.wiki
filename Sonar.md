<pluginGroups>
   <pluginGroup>org.sonarsource.scanner.maven</pluginGroup>
</pluginGroups>
 
 
<profiles>
    <profile>
      <id>sonar</id>
      <activation>
          <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
          <sonar.host.url>
            http://github.ferPiece.com.py:9000
          </sonar.host.url>
          <sonar.login>usuario</sonar.login>
          <sonar.password>password</sonar.password>
      </properties>
    </profile>
</profiles>