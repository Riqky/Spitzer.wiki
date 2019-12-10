# Usage

There are many command's in spitzer to suit your, but mainly HackDefense's needs. All of spitzer's commands are listed and explained here. If you get any errors or have a problem, please consult the [FAQ](https://github.com/Riqky/Spitzer/wiki/FAQ). If there are any questions or suggestion, feel free to open an issue.

### run
Runs the `scan` command and then the `exploit` command over the results. basicly just a shortcut.

### exit
Exits the application gracefully. It preforms a cleanup of the `chache` folder and it is best practice to use this command over closing the window. If the temporary files stay, there is a chance spitzer will scan the previous targets. If spitzer crashes it will copy the chache folder to the working directory.

### exploit
Runs all the exploit modules. These modules are in the folder `exploiters` and defined in `data.json`. The results of the tests are send to the results, so they can be exported.

### help
Displays the help for all commands. To get more information about the command, use `help <command>`. ? can also be used

### options
Shows all the parameters that can be set in spitzer. every option has their own explaination. If you want to change the default value, you have to edit `config/config.json` in the install dir.

### quit
Same as exit

### scan
Runs the network scans. First it runs Masscan twice (this can be changed in the options), then on the results of Masscan it runs Nmap, with the flags `-nP`, `-sV` and those set in the options. Masscan is likely to miss stuff and does not work properly on small ranges, if you want to run only nmap, set `times` to `0` in the options

### set
Is used to set the values in options. Format: `set <key> <value>`. You can use spaces or qoutes in the value to add more info. If you want to add a qoute, you have to escape it: `\"`.

### shell
Executes a shell command in the working directory. The commands are run through `shlex` for filtering, so some commands may  not work as expected

### EOF
Quits the pogram. This is executed when you press CRTL+D.