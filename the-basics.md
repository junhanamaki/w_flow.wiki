All objects that include WFlow::Process are ready to be reused in other Processes to compose a workflow. You then define a method called perform where you do your business logic, and invoke it by calling run:

```ruby
# create Process
class SimpleProcess
  include WFlow::Process

  def perform
    # do something
  end
end

# call it
SimpleProcess.run
```

Method run accepts an hash as an argument, which will become available inside the process as flow.data:

```ruby
class SimpleProcess
  include WFlow::Process

  def perform
    # user_id available as flow.data.user_id
  end
end

SimpleProcess.run(user_id: 10)
```

If you want Process to output values, you can save as attributes in flow.data, and will than become available in returned object from run:

```ruby
class SimpleProcess
  include WFlow::Process

  def perform
    flow.data.hello_world = 'Hello world'
  end
end

report = SimpleProcess.run
puts report.data.hello_world
```

As mentioned early, Processes can be reused to compose a workflow, to do so use the method execute:

```ruby
class ComplexProcess
  # you can pass as many Processes as you want
  execute SimpleProcess, AnotherSimpleProcess

  def perform
    # do something
  end
end
```

Processes in execute will be called before perform, so in this case it will first run SimpleProcess, followed by AnotherSimpleProcess, and lastly call perform of ComplexProcess.

This is the basics, you should check [Execution order](https://github.com/junhanamaki/w_flow/wiki/Execution-order) to see what other stuff we can do inside a Process.