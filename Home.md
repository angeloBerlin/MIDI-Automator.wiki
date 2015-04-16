#Development

![component diagram](http://midi-automator.com/sites/default/files/component_diagram.png)

##Libs
Add the the following libs to your classpath:

``` haxe
/lib/sikulixapi.jar
```

##Build

Run the Maven file `pom.xml` with the phases `mvn clean verify`.

It will build an OS-specific installer to the directory `/build/<OS>` in your project. 

**Note:** The MAC version can only be built on a Macintoch and the Windows version can only be built on a Windows system.