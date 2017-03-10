Welcome to the Howtos wiki!

### RestSharp + Json.NET
How to use RestSharp in combination with Newtonsoft.Json (aka JSON.NET)

```
PM> Install-Package RestSharp
```

```
PM> Install-Package Newtonsoft.Json
```

We'll also use this utility class `JsonSerializer` which can be found [here on Github](https://github.com/restsharp/RestSharp/blob/86b31f9adf049d7fb821de8279154f41a17b36f7/RestSharp/Serializers/JsonSerializer.cs). 


---

Resources used:

* RestSharp on http://restsharp.org/ and https://github.com/restsharp/RestSharp
* Json.NET on https://www.nuget.org/packages/Newtonsoft.Json/
* JsonSerializer.cs utility class on https://github.com/restsharp/RestSharp/blob/86b31f9adf049d7fb821de8279154f41a17b36f7/RestSharp/Serializers/JsonSerializer.cs
* Json to C#: http://json2csharp.com/ _Tool that generates a json string into POCO objects._
* Thanks to this StackOverflow question and answer: http://stackoverflow.com/questions/21633649/restsharp-serialization-to-json-object-is-not-using-serializeas-attribute-as-ex
