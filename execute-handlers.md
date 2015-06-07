execute method allows the definition of Process dependencies that needs to be executed, thus allowing us to compose workflows. But this by itself may not be enough, what if we need a more fine grained control, like only do this if some condition is true? You can pass an hash of handlers to configure each execute (all handlers accept a symbol, string or proc):

```ruby
class TestProcess
  include WFlow::Process

  execute ThisOne,           if: :execute_this_one?

  execute ThatOne,           unless: 'execute_that_one?'

  execute ThisRaisesFailure, failure: -> { false }

  execute ThisRaisesStop,    stop: :stop_this_one?

  execute BulkOperation,     around: :call_many_times

  execute Combined,          if: -> { true }, around: :do_stuff, failure: -> { false }
end
```

## Handlers

### if

executes passed Processes if handler returns true

### unless

executes passed Processes unless handler returns true

### stop

handler is invoked when a Process passed to execute raises a stop. If handler returns false it will cancel the stop order and execute the next element.

### failure

handler is invoked when a Process passed to execute raises a failure. If handler returns false it will cancel the failure order and execute the next element. The message passed to failure! will still be logged in failure_log on report.

### around

when around handler is set you'll have to execute the Processes manually, to do so the handler will be invoked with one argument (worker), on which you have to call method run to execute the Processes:

```ruby
class SampleProcess
  include WFlow::Process

  execute BulkOperation, around: :call_many_times

  def call_many_times(worker)
    10.times do
      worker.run
    end
  end
end
```

method run can also be invoked with an hash, where you can set failure and stop handlers:

```ruby
class SampleProcess
  include WFlow::Process

  execute BulkOperation, around: :call_many_times

  def call_many_times(worker)
    10.times do
      worker.run(failure: -> { false }, stop: -> { false })
    end
  end
end
```