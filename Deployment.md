## Install GPG
For successful deployment you need `gpg` or `gpg2` command available in your command line. For that you need to install https://www.gnupg.org/

## Generate GPG key

`gpg --gen-key`

## Publish your GPG key

`gpg --keyserver keyserver.ubuntu.com --send-keys CA925CD6C9E8D064FF05B4728190C4130ABA0F98
`

**Note: change CA925CD6C9E8D064FF05B4728190C4130ABA0F98 to your generated key**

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

Change gpg.passphrase to yours

**Note: gpg.executable could be gpg or gpg2, please check chich one is available for you**

## Check Java and Maven versions
Make sure you have right version of Java and Maven. I'm using Maven 3.9.5 and Java 17.0.8

## Change version and deploy
Сhange our artifact version to the new one and deploy

`mvn versions:set -DnewVersion=1.2.3` 
**Note: change 1.2.3 to your new version. The latest version you can check [here](https://repo1.maven.org/maven2/io/github/bobocode-breskul/bring/)**

`mvn clean deploy`

## More

If you have `gpg: signing failed: Inappropriate ioctl for device` error, run this command `export GPG_TTY=$(tty)`