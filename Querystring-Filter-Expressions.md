Filter expressions available [page is wip]

See System.Linq.Dynamic for more information.  This library ends up translating this Querystring Filter Expressions to Dynamic Linq Expressions, so the context of the field names directly maps to the top level Type/Class being queried.

Given a simple Order Type that EntityFramework code first built tables from:

```csharp
public class Order
{
    public int OrderId { get; set; }
    public string PONumber { get; set; }
    public IEnumerable<OrderDetail> OrderDetails { get; set; }
}
public class OrderDetail
{
    public int? ProductId { get; set; }
    public string Description { get; set; }
}
```

Format is simple:
- find a specific order: `orderid[eq]=1`
- find orders with purchase order numbers that start with 2000232: `ponumber[startswith]=2000232`
- find orders that have a specific productid in the order details: `orderdetails.productid[eq]=42`
- find orders with text in a line detail description: `orderdetails.description[contains]=TEST`

# Operators

- Equal (eq)
- NotEqual (neq)
- LessThan (lt)
- LessThanOrEqual (lte)
- GreaterThan (gt)
- GreaterThanOrEqual (gte)
- StartsWith (sw) _strings only_
- EndsWith (ew) _strings only_
- Contains 