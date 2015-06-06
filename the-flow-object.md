The flow object can be accessed at any time in a Process, and it allows to access data and also to control the flow.

## flow attributes and methods

### data

For a Process that is invoked with the following hash:

```ruby
Test.run(test_text: 'hello')
```

The flow will make hash available under object data:

```ruby
class Test
  include WFlow::Process

  def perform
    puts flow.data.test_text
  end
end
```

### stop!

When invoked it will immediately stop the execution of the Process in which it was invoked, and unless handled it will also stop the main Process. This will 

### skip!

