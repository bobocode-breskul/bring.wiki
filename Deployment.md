## Install GPG
For successful deployment you need `gpg` or `gpg2` command available in your command line. For that you need to install https://www.gnupg.org/

## Add changes to ~/.m2/settings.xml file

```xml
  <servers>
    <server>
      <id>ossrh</id>
      <username></username>
      <password></password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>gpg</gpg.executable>
        <gpg.passphrase></gpg.passphrase>
      </properties>
    </profile>
  </profiles>
```

Ask Ruslan in private message:
- server username
- server password
- gpg.passphrase

**Note: gpg.executable could be gpg or gpg2, please check chich one is available for you**

## Recieve GPG public key
gpg --keyserver keyserver.ubuntu.com --recv-keys 9E5F5FE1F8C7117A57AC5AAC06C1871408180246

## Check java and maven versions
Make sure you have right version of Java and Maven.
The versions that work for me: Maven 3.9.5 and Java 17.0.8

## Change version and deploy
After that you need to change our artifact version to the new one and deploy

`mvn versions:set -DnewVersion=1.2.3` 
**Note: change 1.2.3 to your new version**

`mvn clean deploy -P release`