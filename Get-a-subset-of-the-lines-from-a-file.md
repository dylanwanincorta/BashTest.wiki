Typically we have to do this due to the file is too big to share.

If you know the line number, here is the command:

sed -n '20,200p;201q' big_file > new_file

