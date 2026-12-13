shell scripting => a way to automate a particular task rather than doing it manually (automation)

- #!/ => this is called shebang bin/bash or dash or sh or ksh, this are the executables, in order to execute the script 

- difference between sh and bash, previously they were doing the same thing something to do with linking. (please explain in clear understanding)

- ./ or sh is used to execute a file

- always include comments # in order for other peeps to understand what is your script doing.

- use echo messages to explain what each command is doing

- set -x => this command set the commands in debug mode

- awk => this command helps you get a specific detail, for example the PID

- grep name test | awk -F" " '{print $4}' => this command filters out a specific info such as name, age, employee number, etc.

- set -e => exit the script when there is an error

- set -o pipefail

- curl => this command retrieves information from the internet.

- wget => this will download the log file (not effective as curl)

- find => this will find using the location you give.

- trap => this is used to trap signals (trap "echo dont use the ctrl+c" SIGINT)