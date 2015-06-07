execute method allows the definition of Process dependencies that needs to be executed, thus allowing us to compose workflows. But this by itself may not be enough, what if we need a more fine grained control, like only do this if some condition is true? You can pass an hash of handlers to configure each execute:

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

