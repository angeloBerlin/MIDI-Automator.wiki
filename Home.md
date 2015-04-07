#Develepoment

![component diagram](http://midi-automator.com/sites/default/files/component_diagram.png)

##Libs
Add the the following libs to your classpath:

``` haxe
/lib/sikulixapi.jar
```

##Build

Run the ANT file `build.xml`.

It will build an OS-specific installer to the directory `/build/<OS>` in your project. 

**Note:** The MAC version can only be built on a Macintoch and the Windows version can only be built on a Windows system.

#Tests

You can find a bunch of JUnit tests in the project "Midi Automator Tests". These tests assume that you have build and installed MIDI automator to the default location. 

##Libs
Add the the following libs to your classpath:

``` haxe
/lib/hamcrest-core-<version>.jar
/lib/junit-<version>.jar
/lib/sikulixapi.jar
```

##Preconditions Windows

Developed on Windows 7 x64.

* Install the virtual MIDI driver [LoopBe1](http://nerds.de/en/download.html).
* Set your text size to 100% when running the GUI tests on Windows.
* When running GUI tests that open&nbsp;files on Windows be sure to close all windows except your IDE and MIDI Automator.
* Add a user environment variable %MIDIAUTOMATORGIT% pointing your git repository.

##Preconditions Macintosh

Developed on MacOS 10.10

* Use the internal IAC drivers as virtual MIDI drivers.
* Add a user environment variable $MIDIAUTOMATORGIT pointing your git repository.

###How To Add System Variables On Macintosh

Add a startup configuration file:

`~Library/LaunchAgents/com.midi-automator.dev.environment.plist`

``` haxe
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>com.midi-automator.dev.environment</string>
    <key>ProgramArguments</key>
    <array>
      <string>sh</string>
      <string>-c</string>
      <string>launchctl setenv MIDIAUTOMATORGIT &amp;apos;path/to/your/git/repository&amp;apos;</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <dict/>
</plist>
```

Re-Login the your current user or load the configuration with:

`launchctl load ~/Library/LaunchAgents/com.midi-automator.dev.environment.plist`