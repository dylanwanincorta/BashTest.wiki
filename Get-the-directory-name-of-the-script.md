Inside the script, you can get the whole path where the script is located

    DIR=$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )

Here is an excellent article: [The Right Way to Get the Directory of a bash Script](http://www.ostricher.com/2014/10/the-right-way-to-get-the-directory-of-a-bash-script/)