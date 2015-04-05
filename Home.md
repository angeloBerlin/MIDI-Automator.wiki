<img alt="component diagram" src="/sites/default/files/component_diagram.png" title="MIDI Automator component diagram" />

#Tests

You can find a bunch of JUnit tests in the project "Midi Automator Tests".

##Preconditions Windows

Developed on Windows 7 x64.

* Install the virtual MIDI driver <a href="http://nerds.de/en/download.html" target="_blank">LoopBe1</a>.
* Set your text size to 100% when running the GUI tests on Windows.
* When running GUI tests that open&nbsp;files on Windows be sure to close all windows except your IDE and MIDI Automator.
* Add a user environment variable %MIDIAUTOMATORGIT% pointing your git repository.

##Preconditions Macintosh##

Developed on MacOS 10.10

* Use the internal IAC drivers as virtual MIDI drivers.
* <a href="#How To Add System Variables On Macintosh">Add a user environment variable</a> $MIDIAUTOMATORGIT pointing your git repository.

###<a name="How To Add System Variables On Macintosh">How To Add System Variables On Macintosh</a>

Add a startup configuration file:

`~Library/LaunchAgents/com.midi-automator.dev.environment.plist`

`<?xml version="1.0" encoding="UTF-8"?>`
`<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">`
`<plist version="1.0">`
`  <dict>`
`    <key>Label</key>`
`    <string>com.midi-automator.dev.environment</string>`
`    <key>ProgramArguments</key>`
`    <array>`
`      <string>sh</string>`
`      <string>-c</string>`
`      <string>launchctl setenv MIDIAUTOMATORGIT &amp;apos;path/to/your/git/repository&amp;apos;</string>`
`    </array>`
`    <key>RunAtLoad</key>`
`    <true/>`
`    <dict/>`
`</plist>`

Re-Login the your current user or load the configuration with:

`launchctl load ~/Library/LaunchAgents/com.midi-automator.dev.environment.plist`
