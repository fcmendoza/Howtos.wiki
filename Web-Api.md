From `New Project -> Online` search for and choose `WebApi 2 Empty Template` from Lee Cheneler

![image](https://cloud.githubusercontent.com/assets/904058/23881577/8e87de7a-0818-11e7-8d2f-073b855cdece.png)

## Routing

From: https://docs.microsoft.com/en-us/aspnet/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2

### Example

```csharp
public class FitbitController : ApiController {
    [HttpGet]
    public IHttpActionResult Summaries([FromUri]SummaryRequest request) {
        var summaries = new List<FoodSummary> {
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-5), CaloriesTotal = 1500, ProteinTotal = 80, CarbsTotal = 180 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-4), CaloriesTotal = 1700, ProteinTotal = 100, CarbsTotal = 200 },
        };
        return Ok(summaries);
    }

    [Route("customers/{customerId}/orders")]
    [HttpGet]
    public IEnumerable<FoodSummary> FindOrdersByCustomer(int customerId) {
        var summaries = new List<FoodSummary> {
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-5), CaloriesTotal = 1500, ProteinTotal = 80, CarbsTotal = 180 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-4), CaloriesTotal = 1700, ProteinTotal = 100, CarbsTotal = 200 },
        };
        return summaries;
    }

    [HttpGet, Route("fitbit/summaries")]
    public IHttpActionResult GetSummaries([FromUri]SummaryRequest request) {
        var summaries = new List<FoodSummary> {
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-5), CaloriesTotal = 1500, ProteinTotal = 80, CarbsTotal = 180 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-4), CaloriesTotal = 1700, ProteinTotal = 100, CarbsTotal = 200 },
        };
        return Ok(summaries);
    }
}
```

The following requests will work each matching the 3 methods below respectively. Note how the first and third requests below look similar except that the first one has `api` as part of the Url.

```
GET http://localhost:58949/api/fitbit/summaries?from=2017-03-01&to=2017-03-13 HTTP/1.1
GET http://localhost:58949/customers/1/orders HTTP/1.1
GET http://localhost:58949/fitbit/summaries?from=2017-03-01&to=2017-03-13 HTTP/1.1
```

All of the following endpoints will work:

1. http://nodex.azurewebsites.net/customers/1/orders
2. http://nodex.azurewebsites.net/fitbit/summaries
3. http://nodex.azurewebsites.net/api/fitbit
4. http://nodex.azurewebsites.net/api/fitbit/summaries
5. http://nodex.azurewebsites.net/api/fitbit (this is exactly the same endpoint as #4)

## Swagger

Install Swagger using the Package Manager Console

```
PM> Install-Package Swashbuckle
```
![image](https://cloud.githubusercontent.com/assets/904058/24776646/8b9f6ba8-1ad6-11e7-97ce-7b27fcec3fb6.png)

Then run the project. In the browser go to `http://localhost:{portnumber}/swagger`. It works out of the box with no additional configuration.

![image](https://cloud.githubusercontent.com/assets/904058/24776696/cdfbfc32-1ad6-11e7-8374-cf8be0ecac6a.png)

For example: http://nodex.azurewebsites.net/swagger

![image](https://cloud.githubusercontent.com/assets/904058/24776799/43895936-1ad7-11e7-9284-537fe4e6a1a3.png)

--- 

Azure Table Storage

* https://docs.microsoft.com/en-us/azure/storage/storage-dotnet-how-to-use-tables
* https://docs.microsoft.com/en-us/azure/storage/storage-create-storage-account#create-a-storage-account
* https://azure.microsoft.com/en-us/services/storage/tables/
