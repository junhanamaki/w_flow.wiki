All objects that include WFlow::Process are ready to be reused in other Processes to compose a workflow. You than define a method called perform where you do your business logic, and invoke it by calling run:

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

