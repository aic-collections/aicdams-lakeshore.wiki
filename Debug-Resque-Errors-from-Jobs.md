Here's a quick-and-easy way to write Resque debugging information into a custom (and therefore extremely pertinent/quiet) log file:

```
    Resque.logger = Logger.new(Rails.root.join('log', "#{Rails.env}_resque.log"))
    Resque.logger.level = Logger::DEBUG
    Resque.logger.debug("Useful error message from failing job")
```

Putting these lines into the beginning of a job's perform method and restarting the app should let you write debugging statements from that method. Here's an example, of an example test class that raises an error:

```
class Lakeshore::TestFailJob < ActiveJob::Base
  queue_as :test_fail

  def perform
    Resque.logger = Logger.new(Rails.root.join('log', "#{Rails.env}_resque.log"))
    Resque.logger.level = Logger::DEBUG
    Resque.logger.debug("Useful error message from failing job")
    raise StandardError
  end
end
```