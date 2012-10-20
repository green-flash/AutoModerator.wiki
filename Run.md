There are several ways to run Automoderator.

# Windows Batch File
This runs Automoderator every 3 minutes. It prints out a timestamp. It can be paused with a keypress.

    :loop
    time /t
    python modbot.py
    timeout /t 180
    goto loop


# Bash Shell
This runs Automoderator every 3 minutes, except between the hours of 0100 and 0600 every 7 minutes. It prints out a timestamp.

    #!/bin/bash
    while true
    do
            curhour=$(date +%H)
            date "+%Y%m%d %X"
            python modbot.py
            if [ $curhour -ge 1 -a $curhour -lt 6 ]
            then
                    sleep 7m
            else
                    sleep 3m
            fi
    done
