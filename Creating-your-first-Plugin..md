On this page you will learn how to create your first plugin. I will only show you how to install it with maven. This means you need to have maven installed.

## Installing xLib as a maven library.
To be able to use xLib you have to install it as a maven library. This can be done with the following maven command:

### Jar File
`mvn install:install-file -Dfile=<path-to-file>`

### Cloned repository
`mvn install`
_You have to execute this command in the folder where you cloned xLib._

## Add xLib to your pom
To be able to use xLib in your plugin you have to add this dependency to your pom
```<dependency>```
    ```<groupId>io.github.com.geertbraakman</groupId>```
    ```<artifactId>xLib</artifactId>```
    ```<version>${version}</version>```
    ```<scope>compile</scope>```
```</dependency>```