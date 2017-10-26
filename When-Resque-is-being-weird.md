Sometimes, Resque is doing something unexpected, which manifests in the form of accumulating resque errors.  This is not an optimal situation as errors are undesirable, sometimes.   This may occur - and, in fact, be more likely to occur - shortly after a release/deployment.  If that is the case, then the resque errors may not indicate a problem with the recent release but a failure to cleanly cycle resque.  Things to do if faced with these symptoms (recent code deployment followed by errors stacking up):

1. Restart resque (unless you know you did this already after you deployed the code, in which case proceed to step 2).
2. Check if the problem is solved, if not...
3. Stop resque: `sudo service resque stop`
4. Look for stale resque processes: `ps -ef | grep resque`    (If you see many, many lines of output from that command, then you have stale processes.)
5. Get rid of stale processes:
   1. Switch to rbrun user: `sudo -u rbrun bash`
   2. Kill the stale processes: `ps -ax | grep resque | awk '{ print $1 }' | xargs kill`
   3. Back to you: `exit`
6. Start resque: `sudo service resque start`
7. Check if the problem is solved.

If item '7' is negative, then you likely have a code issue on your hands.  Call KevinM or Adam, use the bat phone in the corner.


