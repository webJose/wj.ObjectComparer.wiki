[[https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_64.png|alt=webJose's ObjectComparer]]

# Property Value Comparison Customization

[(Esta página en Español)](Property-Value-Comparison-Customization-es)

As you are probably aware by now, this library compares property values using `IComparer` objects.  For the most part and most common property types, the .Net framework provides suitable implementations.  It can even provide a suitable implementation for user defined types as long as the data type implements the `IComparable` interface.

But there may be times when a custom comparison is desired.  For example, it may be possible that a property of interest is of a data type that does not implement `IComparable`, or the default comparison algorithm is not appropriate for your particular situation.

For cases like this one, custom `IComparer` implementations can be created and given to object comparer objects for use.  The object comparer's comparison routine can search for registered custom `IComparer` objects registered either with the comparer object itself, or with the `Scanner`.

Providing a custom `IComparer` is a very simple process.  Simply code the class, then provide an instance of that class either to the `Scanner` or the object comparer object itself.

## Step 1:  Create the Custom IComparer

```c#
//A comparer that strips out the times before comparing.
public class CustomDateComparer : IComparer
{
    #region Methods
    private DateTime StripTimeOut(DateTime value)
    {
        return new DateTime(value.Year, value.Month, value.Day);
    }
    #endregion

    #region IComparer
    public int Compare(object x, object y)
    {
        DateTime newX = StripTimeOut((DateTime)x);
        DateTime newY = StripTimeOut((DateTime)y);
        return newX.CompareTo(newY);
    }
    #endregion
}
```

## Step 2:  Register the Custom IComparer

It can be done directly with the `Scanner`:

```c#
Scanner.RegisterGlobalComparerForType(typeof(DateTime), new CustomDateComparer());
```

Or it can be given to the object comparer object itself, either using [fluent interface comparer configuration](Fluent-Interface-Comparer-Configuration) or directly using the `Comparers` collection.

```c#
//Fluent Interface Comparer Configuration:
ObjectComparer oc = ComparerConfigurator.Configure<PurchaseOrder>()
    .AddComparer<DateTime>(new CustomDateComparer())
    .CreateComparer();

//Directly using the Comparers collection:
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
oc.Comparers.Add(typeof(DateTime), new CustomDateComparer());
```
