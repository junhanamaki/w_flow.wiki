Process.run will return a report, which gives you access to the generated data and the check the state of a worflow:

```ruby
report = Process.run
```

### data

Returns the same data object as flow.data:

```ruby
output = report.data.output
```

### success?

Indicates if it was success or not:

```ruby
do_something if report.success?
```

### failure?

Indicates if a failure was raised during a Process:

```ruby
do_something if report.failure?
```

### failure_log

Returns an array with all the messages that where passed to flow.failure! during Process execution:

```ruby
report.failure_log.each do |log|
  puts log
end
```