## What is the difference between source and . in BASH?

. is synonymous with source in bash

It runs the commands in the script file within the same process.

source or dot both can be use to run a script.

    . <script file>
    source <Script file>


## File execution with dot space versus dot slash

dot space is for running a shell scrip within the same process and it uses the same shell.

It inherits the environment variables from the current shell env
It may modify the current env after running.

If you want to have a separate process and to avoid the script modify or inherit the env variables, use

    dot slash <file name>
    ./<file name>

This runs an executable script.

1. The file needs to have the executable privilege.

  You can make a file runnable by

      chmod u+x <file name>

2. the file needs to be in $PATH or you need to specify the location

  The reason why we need 

  dot slash

  is to let Unix system know that the file or the command I would like to execute is under the current path.

  It is because the current directory is not in the $PATH.

  When running an executable, Linux search the directory list in $PATH to find the program.

  If your have . as part of the $PATH variable, or you are putting a executable script in a directory that is already in the $PATH, you don't need to use ./<executable file name>










