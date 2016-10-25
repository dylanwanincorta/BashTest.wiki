Typically we have to do this due to the file is too big to share.

If you know the line number, here is the command:

sed -n '20,200p;201q' big_file > new_file

* 20 is the starting line
* 200 is the last line to be printed
* 201 means stop looking further



