How to use RestSharp in combination with Newtonsoft.Json (aka JSON.NET)

#### UPDATE:

We don't have to use Newtonsoft.Json to deserialize custom properties via `[RestSharp.Serializers.SerializeAs()] `. It can be all done by RestSharp as follows (so, no need to use a custom `JsonSerializer` and we can just use the one that come out of the box with RestSharp):

```csharp
...
IRestResponse<User> response = _client.Execute<User>(request); // Automatically deserializes the response into a typed object. (see https://github.com/restsharp/RestSharp/wiki/Deserialization for more information)
request.JsonSerializer = new RestSharp.Serializers.JsonSerializer();
var user = response.Data;
...
```

---

To consume REST services in .NET we can use RestSharp to perform requests to such API services. We can optionally use Newtonsoft.Json (aka JSON.NET) to helps us with the serialization/deserialization process.

First install the following Nuget packages in your project:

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


## POSTing data 

```csharp

public ServiceClient() {
            string baseUrl = "https://api.lob.com/v1";
            _client = new RestClient(baseUrl);
        }

private void CreateAddress() {
            var address = new AddressBase {
                description = "James - Work",
                name = "James Jameson",
                company = "Company Inc.",
                phone = "(510) 249-3651",
                email = "steve@tesla.com",
                address_line1 = "7100 Stevenson Blvd",
                address_line2 = "Office 11",
                address_city = "Fremont",
                address_state = "CA",
                address_zip = "94538",
                address_country = "US"
            };

            string url = "addresses";

            var request = new RestRequest(url, Method.POST);
            request.AddHeader("Authorization", $"Basic {_apiKey}");
            //request.RequestFormat = DataFormat.Json;
            //request.AddJsonBody(address);
            request.AddJsonBody(address);

            var response = _client.Execute<Address>(request);

            Console.WriteLine(response.Content);
        }
```

---

Resources used:

* RestSharp on http://restsharp.org/ and https://github.com/restsharp/RestSharp
* Json.NET on https://www.nuget.org/packages/Newtonsoft.Json/
* JsonSerializer.cs utility class on https://github.com/restsharp/RestSharp/blob/86b31f9adf049d7fb821de8279154f41a17b36f7/RestSharp/Serializers/JsonSerializer.cs
* Json to C#: http://json2csharp.com/ _Tool that generates a json string into POCO objects._
* Thanks to this StackOverflow question and answer: http://stackoverflow.com/questions/21633649/restsharp-serialization-to-json-object-is-not-using-serializeas-attribute-as-ex
