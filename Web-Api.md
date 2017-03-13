From `New Project -> Online` search for and choose `WebApi 2 Empty Template` from Lee Cheneler

## Routing

From: https://docs.microsoft.com/en-us/aspnet/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2

### Example

```csharp
public class FitbitController : ApiController
{
    [HttpGet]
    public IHttpActionResult Summaries([FromUri]SummaryRequest request)
    {
        var summaries = new List<FoodSummary>
        {
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-5), CaloriesTotal = 1500, ProteinTotal = 80, CarbsTotal = 180 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-4), CaloriesTotal = 1700, ProteinTotal = 100, CarbsTotal = 200 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-3), CaloriesTotal = 1750, ProteinTotal = 120, CarbsTotal = 240 },
        };

        return Ok(summaries);
    }

    [Route("customers/{customerId}/orders")]
    [HttpGet]
    public IEnumerable<FoodSummary> FindOrdersByCustomer(int customerId)
    {
        var summaries = new List<FoodSummary>
        {
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-5), CaloriesTotal = 1500, ProteinTotal = 80, CarbsTotal = 180 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-4), CaloriesTotal = 1700, ProteinTotal = 100, CarbsTotal = 200 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-3), CaloriesTotal = 1750, ProteinTotal = 120, CarbsTotal = 240 },
        };

        return summaries;
    }

    [HttpGet, Route("fitbit/summaries")]
    public IEnumerable<FoodSummary> GetSummaries()
    {
        var summaries = new List<FoodSummary>
        {
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-5), CaloriesTotal = 1500, ProteinTotal = 80, CarbsTotal = 180 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-4), CaloriesTotal = 1700, ProteinTotal = 100, CarbsTotal = 200 },
            new FoodSummary { Date = DateTime.Now.Date.AddDays(-3), CaloriesTotal = 1750, ProteinTotal = 120, CarbsTotal = 240 },
        };

        return summaries;
    }
}
```

This will work the 3 methods above respectively. Note how the first and third request below look similar except that the first one has `api` as part of the Url.

```
GET http://localhost:58949/api/fitbit/summaries?from=2017-03-01&to=2017-03-13 HTTP/1.1
GET http://localhost:58949/customers/1/orders HTTP/1.1
GET http://localhost:58949/fitbit/summaries 
```




