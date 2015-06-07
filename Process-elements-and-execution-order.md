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

  # perform get called after all Processes in execute finishes
  def perform
  end

  # will be called for all executed Processes after the main Process concludes
  def finalize
  end

  # this will be called when a flow failure is signaled
  def rollback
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