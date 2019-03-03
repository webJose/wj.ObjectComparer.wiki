# Property Comparison Result Interpretation ![webJose's ObjectComparer](https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_32.png)

[(Esta página en Español)](Property-Comparison-Result-Interpretation-es)

Sometimes you will most likely be at least curious about the result of comparing two individual property values, and sometimes you will only be interested in an overall different/same judgement.  This is achieved with the different `Compare()` method overloads of the `ObjectComparer` class.

There are two overloads of the `Compare()` method:  One that returns the overall judgement as a Boolean value that optionally takes a collection where to save the individual property comparison results, and another one that returns a collection of individual property comparison results as return value, but returns the overall judgement using an **out** parameter.  Both run the exact same comparison routine, and they exist merely for your comfort.

## Overall Judgement

Both overloads of the `Compare()` method provide a way to obtain this value:

```c#
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
bool isDifferent = oc.Compare(op1, op2);
//Or:
var results = oc.Compare(op1, op2, out isDifferent);

//Either way, the isDifferent variable contains the sought Boolean value.
```

Once the comparison result is obtained in the example above, the `isDifferent` variable contains the overall judgement:  It will be `True` if at least one property value comparison yielded a `ComparisonResult.NotEqual` value; it will be `False` otherwise.  For detailed information read the section entitled [The Result Property](#The-Result-Property).

## Individual Property Comparison Results

Individual property comparison results can be obtained and examined if so desired.  Both `Compare()` overloads are capable of providing a collection of `PropertyComparisonResult` objects.

```c#
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
ICollection<PropertyComparisonResult> resultsInList = new List<PropertyComparisonResult>();
bool isDifferent = oc.Compare(op1, op2, resultsInList);
//Or:
PropertyComparisonResultCollection results = oc.Compare(op1, op2, out isDifferent);
```

**Tip:**  Use the former if you benefit from having the results directly injected into an existing collection object, but use the latter if you do not have an existing collection where to save the results or you want a collection that can access an individual property result by property name.

### The PropertyComparisonResult Class

This class represents an individual property comparison result.  It contains several useful properties that help identify potential data conversion or value errors as well as understand why the comparison result turned out the way it turned out.

| Property | Description |
|----------|-------------|
| Result | An enumerated value that richfully describes the comparison result. |
| Property1 | A `PropertyComparisonInfo` object that reveals the type information used for the property in the first (source) object. |
| Property2 | A `PropertyComparisonInfo` object that reveals the type information used for the property in the second (target) object. |
| Value1 | The source property's value obtained and actually used in the comparison. |
| Value2 | The target property's value obtained and actually used in the comparison. |
| MapUsed | A `PropertyMap` object that the comparison routine deemed appropriate to use. |
| Exception | If value comparison or string coercion for any reason throws an exception, that exception object will be available through this property. |

In production code, 99% of the time you will only be interested in `Result` property, and maybe the `Exception` property.

#### The Result Property

This is the most important piece of information in the individual property comparison result object.  It is an enumerated value that may be a combination of the following indivually-defined values:

| Value Name | Numeric Value | Description |
|------------|---------------|-------------|
| Undefined | 0x0 | Only defined for comparison and initialization purposes.  It has no meaning in the context of the comparison routine and should never appear in the `Result` property. |
| PropertyNotFound | 0x1 | It is added to the `Result` property value if the property in question (a property from the source object) is not found in the target object. |
| Equal | 0x2 | It is added to the `Result` property value if `Value1` and `Value2` are deemed equal. |
| NotEqual | 0x4 | It is added to the `Result` property value if `Value1` and `Value2` are deemed not equal. |
| LessThan | 0xC | It is added to the `Result` property value if `Value1` is deemed smaller than `Value2`.  It actually contains the `NotEqual` flag. |
| GreaterThan | 0x14 | It is added to the `Result` property value if `Value1` is deemed larger than `Value2`.  It actually contains the `NotEqual` flag. |
| PropertyIgnored | 0x20 | It is added to the `Result` property value if type configuration or a property map is set to ignore the property. |
| StringCoercion | 0x1000 | It is added to the `Result` property value if the values of the properties (stored in `Value1` and `Value2`) were converted to a string before being compared.  See [String Coercion](String-Coercion) for more information. |
| Exception | 0x2000 | It is added to the `Result` property value if an exception is thrown.  See the next values. |
| StringCoercionException | 0x6000 | It is added to It is added to the `Result` property value if an exception is thrown during value string coercion. |
| ComparisonException | 0xA000 | It is added to the `Result` property value if an exception is thrown during property value comparison. |
| NoComparer | 0x4000 | It is added to the `Result` property value if the property's data type does not implement `IComparable` and no custom `IComparer` implementation was provided. |

Out of all those values, only some are combined with others, and some will never be combined with others.  The values that are never combined with other values are:  `PropertyNotFound` and `PropertyIgnored`.  This means that the `==` comparison operator may be used to test for them:

```c#
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
var results = oc.Compare(po1, po2, out bool _);
PropertyComparisonResult pcr = results[nameof(PurchaseOrder.Total)];
if (pcr.Result == ComparisonResult.PropertyIgnored) { ... }
```

There is a "practical" exception to the above list of values.  If you are certain that string coercion will not happen for a property, then you may also use the `==` operator to test for `LessThan` and `GreaterThan`.

For all other values, the bitwise AND operator must be used.

**Tip:** The bitwise AND operator *can* be used with result values of `LessThan` and `GreaterThan` if all you care about is to know if the values are different because these values contain the `NotEqual` value:

```c#
if ((pcr.Result & ComparisonResult.NotEqual) == ComparisonResult.NotEqual)
{
    //The actual comparison result may be LessThan, GreaterThan or even NotEqual + NoComparer.
}
```

By reading the comparison algorithm, one can extract the exact possible combinations, but it is not really necessary to do so in order to fully test the `Result` property for anything necessary.  Simply use bitwise AND to test for the presence of any of the other values.

```c#
if ((pcr.Result & ComparisonResult.Equal) == ComparisonResult.Equal)
{
    //The values are equal.
}
if ((pcr.Result & ComparisonResult.NotEqual) == ComparisonResult.NotEqual)
{
    //The values are not equal.
}
if ((pcr.Result & ComparisonResult.StringCoercion) == ComparisonResult.StringCoercion)
{
    //The values were converted to string before being compared.
}
if ((pcr.Result & ComparisonResult.Exception) == ComparisonResult.Exception)
{
    //An exception ocurred.  The actual exception is in pcr.Exception.
    //To find out if the exception ocurred during string coercion or value comparison, see below.
}
if ((pcr.Result & ComparisonResult.NoComparer) == ComparisonResult.NoComparer)
{
    //The property data type is not comparable and no custom IComparer implementation was provided.
}
```

If you remember correctly, you will remember that the comparison routine uses `IComparer` objects to perform comparison.  For any data type, the .Net Framework will attempt to obtain one based on the data type's `IComparable` implementation.  If no such implementation exists, the comparison routine will not be able to determine inequality, and it will default to test for equality.  This means that the result will either be `ComparisonResult.Equal` or `ComparisonResult.NotEqual`, and it will honor the data type's `IEquatable` implementation if availabe, and if not, it will default to reference equality for class types and field equality for struct types.  Once the comparison routine has determined that the values cannot be compared for inequality, the value `ComparisonResult.NoComparer` will be included.  This means that `ComparisonResult.Equal` may appear alone or combined with `ComparisonResult.NoComparer`, but `ComparisonResult.NotEqual` will never appear alone and it will always be a part of `ComparisonResult.LessThan` or `ComparisonResult.GreaterThan`, or will be combined with `ComparisonResult.NoComparer`.

Wow, that was a lot, I think.  Hopefully it is not an overly complex explanation.

Finally, let's talk about the `StringCoercionException` and `ComparisonException`.  Their only purpose is to exactly pinpoint where in the comparison process the exception took place.  Currently the algorithm only traps exceptions at two points:  String Coercion, and Comparison.  These specific exception enumeration values simply exist to provide this information.  The values actually contain the `Exception` value, so if all you care about is whether or not an exception occurred, you are probably better off simply testing for `Exception`.