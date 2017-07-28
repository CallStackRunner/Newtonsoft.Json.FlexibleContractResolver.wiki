Let's assume we have following class:
```cs
public class Person
{
    [JsonProperty("fullname")]
    public string Name { get; set; }
	
    [JsonProperty("years")]
    public int Age { get; set; }
	
    [JsonIgnore]
    public DateTime Birthday { get; set; }
}
```

Such serialization setup is familiar for everyone who at least once customized their classes serialization: we've just tell to serializer ""Name" and "Age" class properties should be bound to "fullname" and "years" JSON properties respectively and Birthday property should be ignored during serialization".
Then you just call JsonConvert.SerializeObject or JsonConvert.DeserializeObject and it works.

OK, now compare this setup with setup provided by this library:

```cs
var configuration = ContractConfiguration.Of
    .Type<Person>((person) =>
    {
        person.Member(p => p.Name).HasJsonBinding("fullname");
        person.Member(p => p.Age).HasJsonBinding("years");
        person.Member(p => p.Birthday).ShouldBeIgnored();
    });
var resolver = new FlexibleContractResolver(configuration);
```

`FlexibleContractResolver` is a `IContractResolver` implementation, so you just pass it to `JsonSerializerSettings` when you need to [de]serialize a person:
```cs
var person = new Person() { Name = "Pavel", Age = 23, Birthday = DateTime.Now.AddYears(-23) };
var serialized = JsonConvert.SerializeObject(person, 
    new JsonSerializerSettings() { ContractResolver = resolver });
```
`serialized` string contains following content:
```json
{
    "fullname":"Pavel",
    "years":23
}
```

## Benefits?

Well, you have a way to store your JSON serialization settings separately from model (very useful is cases when you should serialize model that don't belongs to you, e.g. from third-party library).

It's a matter of taste but another benefit of such way of configuration is an opportunity to use a fluent configuration instead of attributes.