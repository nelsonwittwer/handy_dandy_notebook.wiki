Open structs allow you to create objects with arbitrary attributes. It's like a hash but gives you the ability to use dot notation 'n shit.

```ruby
social_network = OpenStruct.new(
  name: "Twitter",
  url: "httsp://twitter.com"
)

social_network.name
# "Twitter"
```

### Serialization Gotcha
One gotcha when working with OpenStructs as the model you serialize to JSON is that has an instance variable of `@table` and when you call `to_json` it returns all of the instance variables. Woof. In that case you need to do a marshal dump to get rid of that shit. [Stack Overflow](https://stackoverflow.com/questions/7835047/collecting-hashes-into-openstruct-creates-table-entry)

```ruby
[{:a => :b}].collect {|x| OpenStruct.new(x).marshal_dump }.to_json
=> "[{\"a\":\"b\"}]"
```
