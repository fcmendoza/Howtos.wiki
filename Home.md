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


```csharp
using System;
using RestSharp;

namespace ConsoleApplication1 {
    internal class TestApiClient {
        public TestApiClient() {
            string baseUrl = "https://api.github.com";
            _client = new RestClient(baseUrl);
        }

        public void Start() {
            var request = new RestRequest("users/fcmendoza", Method.GET);

            var response1 = _client.Execute(request); // Performs request and returns raw content as a string
            var content = response1.Content;

            Console.WriteLine(content);

            IRestResponse<User> response = _client.Execute<User>(request); // Automatically deserializes the response into a typed object. (see https://github.com/restsharp/RestSharp/wiki/Deserialization for more information)
            request.JsonSerializer = new Utils.JsonSerializer(); // Helps deserialize response as indicated by [RestSharp.Serializers.SerializeAs(Name = "something")]. This helper class can be found here: https://github.com/restsharp/RestSharp/blob/86b31f9adf049d7fb821de8279154f41a17b36f7/RestSharp/Serializers/JsonSerializer.cs
            var user = response.Data;

            Console.WriteLine($"\nLogin={user.Login}, Name={user.Name}, Id={user.Id}, AvatarUrl={user.AvatarUrl}");
        }

        private readonly RestClient _client;
    }
}
```

Note in the `User` class below how we're using `[RestSharp.Serializers.SerializeAs()]` to specify how we want to deserialize the response properties:

```csharp
public class User {
    // Thanks to JsonSerializer(); and Newtonsoft.Json (aka JSON.NET) we can 
    // deserialize the lowercased and underscored properties in the response as Pascal Case (C#'s coding style)
    [RestSharp.Serializers.SerializeAs(Name = "login")] 
    public string Login { get; set; }

    [RestSharp.Serializers.SerializeAs(Name = "id")]
    public int Id { get; set; }

    [RestSharp.Serializers.SerializeAs(Name = "avatar_url")]
    public string AvatarUrl { get; set; }

    [RestSharp.Serializers.SerializeAs(Name = "name")]
    public string Name { get; set; }

    ...
 
}
```

Result:

![image](https://cloud.githubusercontent.com/assets/904058/23810253/a56ad07e-0585-11e7-8cd9-3bcac7b5a8cb.png)

---

Resources used:

* RestSharp on http://restsharp.org/ and https://github.com/restsharp/RestSharp
* Json.NET on https://www.nuget.org/packages/Newtonsoft.Json/
* JsonSerializer.cs utility class on https://github.com/restsharp/RestSharp/blob/86b31f9adf049d7fb821de8279154f41a17b36f7/RestSharp/Serializers/JsonSerializer.cs
* Json to C#: http://json2csharp.com/ _Tool that generates a json string into POCO objects._
* Thanks to this StackOverflow question and answer: http://stackoverflow.com/questions/21633649/restsharp-serialization-to-json-object-is-not-using-serializeas-attribute-as-ex
