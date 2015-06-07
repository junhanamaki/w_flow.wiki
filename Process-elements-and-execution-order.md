A Process can be composed with methods setup, perform, rollback and finalize, and also with any number of dependency Processes using method execute:

```ruby
class DependencyProcess
  def setup
  end

  def perform
  end
end

class TestProcess
  include WFLow::Process

  def setup
    # first method to be invoked, useful to do some initialization before Processes
    # in extend are invoked
  end

  # after setup the Processes passed to execute will be called
  execute DependencyProcess

  def perform
    # perform get called after all Processes in execute finishes
  end

  def finalize
    # will be called for all executed Processes after the main Process concludes, if setup was invoked without raising interrupts
  end

  def rollback
    # this will be called when a flow failure is signaled, for all Processes that concluded method perform
  end
end
```

So this means that for this example, if we did TestProcess.run the execution order would be:

```ruby
TestProcess#setup
DependencyProcess#setup
DependencyProcess#perform
TestProcess#perform
DependencyProcess#finalize
TestProcess#finalize
```

For method execute, you can have as many executes as you want, and pass as many Processes as you need:

```ruby
class TestProcess
  include WFLow::Process

  execute SomeProcess, AnotherProcess, YetAnotherOne

  execute OneMore
end
```

This is useful when we want to configure execute by passing handlers, like:

```ruby
class TestProcess
  include WFLow::Process

  execute AlwaysDoThis

  execute ThisOneOnlySometimes, if: :execute_this_one?

  def execute_this_one?
    [true, false].sample
  end
end
```

Check more about handlers by following [execute handlers](https://github.com/junhanamaki/w_flow/wiki/execute-handlers)