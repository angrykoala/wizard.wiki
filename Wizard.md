Wizard is a terminal-based easy installer/uninstaller for user scripts or binaries, it is programmed as a bash scripts, ([see code here](https://github.com/demiurgosoft/wizard/blob/master/wizard))

### Setup

Download the file wizard, then in terminal write:    
`bash wizard wizard`    
It will ask for your user password, this will "autoinstall" wizard, now it is ready to work

### Documentation

Wizard installs all your scripts or programs in the path `/usr/local/bin/`
to use wizard, simply open a terminal and write `wizard [Option] [file]`, it will automatically install the file (or files) given if they exists, for example `wizard myprogram`, also it is possible to add an options, the following are the possible options in wizard:   
* -install  install the given file (same as not using any option) (e.g. `wizard -install myprogram`)
* -list  show all the files in `/usr/local/bin/ directory` (installed or not by wizard) (e.g. `wizard -list`)
* -remove [files] remove given files from `/usr/local/bin/` directory (e.g. `wizard -remove myinstalledprogram`)
* -help show the reference to use wizard (all the options) (`wizard -help`)
* -removeall remove ALL the files in the `/usr/local/bin` directory (need confirmation)
* -copy [files] copy installed scripts or programs into your actual path (e.g `wizard -copy myinstalledprogram` will copy the program in ./ directory)