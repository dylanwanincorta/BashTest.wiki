This can be a way to move directories from one machine to the other.

My favorites options are -Pazvessh --delete :
```
-a : archive mode (include a lot of default common options, including preserving symlinks)
-z : compress
-v : verbose : show files
-P : show progess as files done/remaining files
-e ssh : do rsync in ssh protocol
--delete : delete files in the destination that are not anymore in the source
```
If you want to exclude all hidden files and directories, you can add the option
```
--exclude=".*"
```