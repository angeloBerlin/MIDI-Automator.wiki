##Configure Maven

###Use correct Maven version
`Window/Eclipse -> Preferences -> Maven -> Installations`

Add your local installation path of Maven 3.3.1

###Set multi project directory
`Window/Eclipse -> Preferences -> Java -> Installed JREs -> Edit`

Default VM Arguments: `-Dmaven.multiModuleProjectDirectory=$M2_HOME`

##Configure Eclipse project from POM
Right click on your project tree and choose `Maven -> Update Project...`.