Install Dapper from Nuget

```
Install-Package Dapper
```
Add using

```cs
using Dapper;
```

Call sproc that retrieved a list of data

```cs
private IEnumerable<Vote> GetVotes_WithSproc(string email, DateTime startDate, DateTime endDate)
        {
            IEnumerable<Vote> votes = null;

            using (var sqlConnection = new SqlConnection(_ivrContext.Database.Connection.ConnectionString))
            {
                _ivrContext.Database.Connection.Open();

                using (var multi = sqlConnection.QueryMultiple("donation.GetUserVotes", new
                {
                    Email = email,
                    StartDate = startDate,
                    EndDate = endDate
                },
                    commandType: CommandType.StoredProcedure, commandTimeout: 5))
                {

                    votes = multi.Read<Vote>();
                }

                _ivrContext.Database.Connection.Close();
            }

            return votes;
        }
```


