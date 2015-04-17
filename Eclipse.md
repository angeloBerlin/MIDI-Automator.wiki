##Configure source folders

Open `Project -> Properties -> Java Build Path -> Source`.
 
Activate checkbox: `Allow output folders for source folders`.

Add the following source folders:

`Midi Automator/src/main/java`
`Midi Automator/src/test/java`

Remove any other source folders.

##Configure Maven

###Use correct Maven version
`Window/Eclipse -> Preferences -> Maven -> Installations`

Add your local installation path of Maven 3.3.1

###Set multi project directory
`Window/Eclipse -> Preferences -> Java -> Installed JREs -> Edit`

Default VM Arguments: `-Dmaven.multiModuleProjectDirectory=$M2_HOME`
