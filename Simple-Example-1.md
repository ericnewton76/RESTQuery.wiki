# Simple Example 1

First, we start of with a standard WebApi controller that returns Orders for a given User.  

```csharp
public UserController : ApiController
{
    [Route("api/user/{userId}/orders")]
    public IHttpActionResult GetOrders(string userId)
    {
        var query = 
          from o in DbContext.Orders
          where o.UserId == userId
          select o;

        return Ok(new { results = query.ToList() });
    }
}

```

We've decided we need to add RESTQuery support to this endpoint, since a lot of users are generating lots of orders.  Some users have over 1000 orders.

1. First we add the Paging and Sorting parameters to the endpoint.  WebApi model binding will automatically bind these values when present, and use the defaults if they were not specified.  Note: There are other ways to accomplish this, if desired:
   - You can add the querystring values as primitive types directly on the parameter list for the action:
`int? start = 0, int? rows = 20, string sort = null`
   - (Coming soon) You can add `[FromUri] RESTQuery.PagingSorting pagingSortingOptions`
2. Install RESTQuery from nuget, and add the statement to Import RESTQuery namespace to get easy access to the primary extension methods that hook onto `IQueryable<T>`
   - `using RESTQuery;`
   - `Import RESTQuery` 

```csharp
using RESTQuery;

public UserController : ApiController
{
    [Route("api/user/{userId}/orders")]
    public IHttpActionResult GetOrders(string userId, int? start = 0, int? rows = 20, string sort = null)
    {
        var query = 
          from o in DbContext.Orders
          where o.UserId == userId
          select o;

        query = query.AddSorting(sort);
        query = query.AddPaging(start, rows);          

        return Ok(new { results = query.ToList() });
    }
}

```

Next, we will add filtering.  Filtering is based on [querystring filter expressions](Querystring Filter Expressions).  Filtering (will have) two options, you can either let all the rest of the querystring values represent the filters and expressions to the call, or (coming soon) group all the filters into multiple "filter=" type querystring values, or (coming soon) use a standardized json format.

```csharp
using RESTQuery;

public UserController : ApiController
{
    [Route("api/user/{userId}/orders")]
    public IHttpActionResult GetOrders(string userId, int? start = 0, int? rows = 20, string sort = null)
    {
        var query = 
          from o in DbContext.Orders
          where o.UserId == userId
          select o;

        query = query.AddFiltering(Request.GetQueryNameValuePairs()); //might need to import System.Net.Http for this extension method

        query = query.AddSorting(sort);
        query = query.AddPaging(start, rows);          

        return Ok(new { results = query.ToList() });
    }
}

```

Now, just one enhancement left... most client DataGrids, UI-Grids, and various other grids, usually need the total count of items that the filter produces.  We can easily add another return value for this:

```csharp
using RESTQuery;

public UserController : ApiController
{
    [Route("api/user/{userId}/orders")]
    public IHttpActionResult GetOrders(string userId, int? start = 0, int? rows = 20, string sort = null)
    {
        var query = 
          from o in DbContext.Orders
          where o.UserId == userId
          select o;

        query = query.AddFiltering(Request.GetQueryNameValuePairs()); //might need to import System.Net.Http for this extension method

        int numFound = query.Count(); // efficiently execute a count of rows in the database context

        query = query.AddSorting(sort);
        query = query.AddPaging(start, rows);          

        return Ok(new { results = query.ToList(), numFound = numFound });
    }
}

```

And you're done.  Wow, pretty easy?