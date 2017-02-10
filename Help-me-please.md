Dear Dr-Bean,
1st of all, my sincere apologies for abusing this feature.
But I don't know how else to get in contact with you.

While looking for a solution to my problem I stumbled upon some old post of yours in https://www.bountysource.com/issues/2549743-syncthing-can-t-start-service-via-web-interface

I (think I) have a similar problem. I've installed the tmux package on my synology, but I can't start it from the DSM UI.
It works fine from the command line through an ssh session, but that defeats the whole purpose :)

There are 2 things I do not understand in your post:
1 You say: "@cytec After replacing the -b flag with a -v for verbose logging (and pushing some output to a logfile), you get..."
Where do you replace this flag and how do you push it to an output file?

2 You say: "So, it works from Package Center if you add this to -x: env HOME=${CONFIG_DIR}..."
What or where is -x? I don't understand.

By the way, my /var/packages/tmux/scripts/start-stop-status looks like:

    #!/bin/sh

    # Package
    PACKAGE="tmux"
    DNAME="tmux"

    case "$1" in
        start)
        exit 0
        ;;
    stop)
        exit 0
        ;;
    status)
        exit 1
        ;;
    log)
        exit 1
        ;;
    *)
        exit 1
        ;;
    esac

(I've noticed 1 difference with the start-stop-status files from other packages. Namely, the $1 wasn't included in quotation marks, so I've added them, but it doesn't make a difference.

So I hope you can help me here out dude, this is driving me nuts!

Thanx in advance.

Please contact me through k.voordetelefoon@gmail.com

KR,

agile_tester