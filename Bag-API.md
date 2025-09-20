# Bag API

## Overview
Bag is the central object in AutoPipe.  
It is passed through all processors and pipelines, carrying data, messages, and execution state.  

A `Bag` can:  
- Store and retrieve objects of any type.  
- Keep metadata, such as debug information or errors.  
- Notify the pipeline to stop execution (e.g., on validation errors).  
- Be converted into a strongly typed result object at the end of the pipeline.  

## Creating a Bag
You don’t usually create a `Bag` directly — pipelines do that for you when you run them.  
However, you can manually create one for testing or isolated execution:

```csharp
using AutoPipe;

var bag = Bag.Create(new { Message = "hello" });
```

### Factory Methods

`Bag.Create()` – creates an empty bag with no initial data.

`Bag.Create(object propertyContainer)` – creates a new bag from an anonymous object or DTO.

`Bag.Create(IDictionary<string, TValue> propertyContainer)` – creates a new bag from a dictionary.  
- *alias:* `Bag.CreateFromDictionary(IDictionary<string, TValue> propertyContainer)`

`Bag.Create(NameValueCollection propertyContainer)` – creates a new bag from a name-value collection.  
- *alias:* `Bag.CreateFromNameValueCollection(NameValueCollection propertyContainer)`

### Constructors

`new Bag()` – creates an empty bag with no initial data.  

`new Bag(object propertyContainer)` – creates a new bag from an anonymous object or DTO.  

`new Bag(debug: true)` – creates a bag that allows debug messages to be added during pipeline execution.  

`new Bag(throwOnMissing: true)` – creates a bag that throws if a requested property is missing when calling `Get<T>`.  

`new Bag(serviceProvider: new ServiceContainer())` – creates a bag with a dependency injector, used to resolve missing properties.  

### Event Hooks

You can also attach event handlers when constructing a bag:

`new Bag(onMessage: (bag, message) => Console.WriteLine(message.Message))` – triggered every time a message is added.  

`new Bag(onError: (bag, error) => Console.WriteLine(error))` – triggered only when an error is added.  

`new Bag(onPropertyAdded: (bag, name, value) => Console.WriteLine($"{name}: {value}"))` – triggered whenever a new property is added.  

`new Bag(onPropertyChanged: (bag, name, oldValue, newValue) => Console.WriteLine($"{name}: {oldValue} → {newValue}"))` – triggered whenever an existing property is overwritten.  

`new Bag(onPropertyRemoved: (bag, name, oldValue) => Console.WriteLine($"Removed {name}: {oldValue}"))` – triggered whenever a property is removed from the bag.  

## Adding Data

You can store and update objects in the bag at runtime:

```csharp
bag.Set("userId", 42);
bag.Set(new Order { Id = 1001, Total = 99.99m });
```

### Dictionary interface

The Bag implements a dictionary-like interface:

- `Add(string key, object value)` – stores a value by key.
```csharp
bag.Add("userId", 42);
```
- `Add(KeyValuePair<string, object> item)` – stores a value by key-value pair.
```csharp
bag.Add(new KeyValuePair<string, object>("role", "admin"));
```
- `bag["property"] = value` – alternative syntax for setting a property.
```csharp
bag["country"] = "USA";
```

It also supports C# collection initializers:

```csharp
var bag = new Bag { ["Id"] = "123", ["Name"] = "Alice" };
```

### Instance methods

- `SetProperty<T>(string name, T value, bool skipIfExists = false)` – sets a property and optionally skips it if it already exists.
```csharp
bag.SetProperty("isActive", true);
bag.SetProperty("email", "test@example.com", skipIfExists: true);
```
- `ApplyProperty<TValue>(string name, TValue value, PropertyModificator modificator)` – variant that uses an enum (`PropertyModificator`) instead of a boolean flag.
```csharp
bag.ApplyProperty("points", 100, PropertyModificator.UpdateValue);
bag.ApplyProperty("score", 200, PropertyModificator.SkipIfExists);
```

### Chaining methods

- `Set(string name, object value, bool skipIfExists = false)` – stores a value by key, allowing you to skip if the property already exists.
```csharp
bag.Set("language", "en").Set("timezone", "UTC");
```
- `SetResult(object value)` – equivalent to `Set("result", value)`.
```csharp
bag.SetResult(new Token("123"));
```
Note: the result property is conventionally used to return a final result from the pipeline.

```csharp
var squareObtainer = new Bag();
squareObtainer
    .Set("Width", 10)
    .Set("Height", 5)
    .SetResult(10 * 5);
```

## Retrieving Data
```csharp
int id = bag.Int("userId");
string message = bag.String("message");
var order = bag.Get<Order>("order");
```

### Generic access

- `Get<T>(string key)` – retrieves a value by key and casts it to the specified type.
```csharp
int id = bag.Get<int>("userId");
```
- `GetOrThrow<T>(string key)` – retrieves a value by key and type, or throws an exception if the key is not found.
```csharp
var order = bag.GetOrThrow<Order>("order"); // throws if "order" missing
```
- `Get<T>(string key, T fallback)` – retrieves a value by key and type, or returns the provided `fallback` if not found.
```csharp
string role = bag.Get("role", "guest");
```
- `Get<T>(string key, Func<T> fallbackFactory)` – retrieves a value by key and type, or executes `fallbackFactory` and returns its result if not found.
```csharp
DateTime created = bag.Get("createdAt", () => DateTime.UtcNow);
```

### Result access

- `GetResult<TResult>(TResult fallback)` – equivalent to `Get("result", fallback)`.
```csharp
int result = bag.GetResult(0);
```
- `GetResult<TResult>(Func<TResult> fallbackFactory)` – equivalent to `Get("result", fallbackFactory)`.
```csharp
var result = bag.GetResult(() => ComputeDefaultResult());
```

### Typed shortcuts

- `String(string key)` / `Int(string key)` / `Bool(string key)` – shortcuts for common primitives.
```csharp
string message = bag.String("message");
bool isActive = bag.Bool("active");
```
- `List<T>(string key)` / `Array<T>(string key)` – shortcuts for lists and arrays.
```csharp
List<string> tags = bag.List<string>("tags");
int[] scores = bag.Array<int>("scores");
```

### Safe retrieval

- `Has<T>(string key, out T value)` – tries to retrieve a value; returns `true` if found.
```csharp
if (bag.Has<int>("age", out var age))
{
    Console.WriteLine($"User age: {age}");
}
```
- `Contains<T>(string key, out T value)` – alternative safe retrieval method.
```csharp
if (bag.Contains<string>("email", out var email))
{
    SendEmail(email);
}
```

## Messages, Debug and Errors

`Bag` supports convenient ways to add, retrieve, and format messages of various types (Information, Warning, Error, Debug).

### Adding Messages

- `AddMessage(PipelineMessage message)` - adds a single PipelineMessage object with text and type.
```csharp
bag.AddMessage(new PipelineMessage("Operation completed successfully", MessageType.Information));
```
- `AddMessages(IEnumerable<PipelineMessage> messages)` - adds multiple messages at once.
```csharp
bag.AddMessages(new []
{
    new PipelineMessage("First message", MessageType.Information),
    new PipelineMessage("Second message", MessageType.Warning)
});
```

### Chaining Methods (Fluent API)

These methods return the current `bag` instance, allowing you to chain calls:

- `Error(string message)` / `Warning(string message)` / `Info(string message)` / `Debug(string message)` – add a message of a specific type.
```csharp
bag.Error("Could not retrieve JSON")
   .Warning("Connection is unavailable")
   .Info("Using default value")
   .Debug($"The value is: {value}")
```

- `ErrorHalt(string message)` / `InfoHalt(string message)` / `WarningHalt(string message)` – add a message and stop the pipeline execution.
- `InfoHaltResult(object value, string message)` - set the result, add an informational message, and stop the pipeline (similar methods exist for Warning and Error).
- `InfoHaltNoResult(object value, string message)` - clear the Result property, add an informational message, and stop the pipeline (similar methods exist for Warning and Error).

### Retrieving messages

- `HasErrors()` / `HasWarnings()` – return `true` if messages of the given type exist.
- `Errors()` / `Infos()` / `Warnings()` / `InfosAndWarnings()` / `WarningsAndErrors()` – return a collection of messages of specific types.
- `Messages()` – return all messages.
- `Messages(MessageFilter filter)` - filter messages by a specific type.
```csharp
string[] messages = bag.Messages(MessageFilter.Info)
```
- `Messages(Func<PipelineMessage, string> format)` - apply a custom formatter to each message.
```csharp
string[] messages = bag.Messages(pm => pm.Message.ToLower())
```
- `Summary()` - return all messages as a single string, separated by new line separator.
- `Summary(string separator)` - define a custom separator.
```csharp
string summary = bag.Summary("<br />");
```

## Converting Bag to Result

At the end of a pipeline, you typically want to convert the contents of a `Bag` into a strongly typed object.

- `To<T>()` – maps the collected values in the `Bag` to a strongly typed object of type `T`.
```csharp
var order = bag.To<Order>();
```
- `As<T>()` - an alias of `To<T>()`
```csharp
var order = bag.As<Order>();
```
- `Update<T>(T object)` - populates the public properties (or fields) of an existing object with the corresponding values from the `Bag`.
```csharp
var order = new Order();
var bag = new Bag { ["Id"] = 23 };
bag.Update(order);

// order.Id == 23
```

Note: if a property type does not match, the method simply skips it without throwing an exception.


## Example

```csharp
var bag = Bag.Create(new { Name = "Alice" });

bag.Set("age", 30);
bag.Debug("Added age field");

if (bag.HasErrors())
{
    Console.WriteLine("Pipeline failed.");
}
else
{
    var person = bag.To<Person>();
    Console.WriteLine($"Created person: {person.Name}, {person.Age}");
}
```

## Summary

- Bag is the backbone of AutoPipe pipelines.
- It carries data, errors, and messages across processors.
- It provides flexible methods to store, retrieve, and transform data.
- At the end of the pipeline, it becomes your result.