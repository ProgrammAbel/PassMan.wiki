With the release of PassMan 1.0, a graphical user interface replaced the command-line tool. This leaves no immediately obvious way to get the command-line version, which probably doesn't matter to many. But right now Windows and macOS users can't get the GUI version, so this is their only offline choice.

### Git Method
One way of getting the old version back is by cloning the repo as usual, but afterwards excecute
`git checkout 05f36e1377851465d696005d5eaa0d312ae62f4d`
to roll back to version 0.7, the last version before 1.0. The only downside of this is that you don't get new features such as the new 15 chatacter limit.

### Repl.it Method
If you want the latest features but in a command-line tool, this may appeal to you. Open [this link](https://repl.it/@AbelBinoop/PassMan) to find a repl.it project (this is what powers the online version.) Copy the code into a file called passman.py and simply run the file from the terminal/command prompt. There is a large downside to this one, though, and that is you wont be able to install the script into your PATH.