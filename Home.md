#Development

![component diagram](http://midi-automator.com/sites/default/files/component_diagram.png)

##Build - Maven 3.3.1

Run the Maven file `pom.xml` with the goals `mvn clean install`.

It will build an OS-specific installer to the directory `/build/<OS>` in your project. 

**Note:** The MAC version can only be built on a Macintoch (due to use of com.oracle.appbundler) and the Windows version can only be built on a Windows system (due to use of NSIS).