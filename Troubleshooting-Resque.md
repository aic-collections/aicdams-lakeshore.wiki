## Decoding Arguments

Arguments are sent to the Resque job as base64-encoded strings. You can decode them to see what the job was trying to run. From the Resque admin page, copy the string from the web page. It will look something like: `BAhvOhlDcmVhdGVEZXJpdmF0aXZlc0pvYgY6CEBpZEkiDlNJLTAwMDIyMQY6BkVU`.

From a Ruby console:

``` ruby
require 'base64'
Base64.decode64("BAhvOhlDcmVhdGVEZXJpdmF0aXZlc0pvYgY6CEBpZEkiDlNJLTAwMDIyMQY6BkVU")
```

## Restarting Jobs

You can restart failed jobs to see if they pass. If they do not, a new failure will appear in the failed queue. If it does pass, you can remove the failed job.