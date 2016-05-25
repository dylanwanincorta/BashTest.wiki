Notes:

* The case statement starts with "case" and ends with "esac"
* There is no "case when"
* It just simply evaluates a variable and branch the codes based on the value returned from the variable.
* '*' can be used to catchall


Here is a good example:

```
case "$1" in
        start)
            start
            ;;
         
        stop)
            stop
            ;;
         
        status)
            status anacron
            ;;
        restart)
            stop
            start
            ;;
        condrestart)
            if test "x`pidof anacron`" != x; then
                stop
                start
            fi
            ;;
         
        *)
            echo $"Usage: $0 {start|stop|restart|condrestart|status}"
            exit 1
 
esac
```
