# Personalización de la Comparación de Valores de Propiedades ![webJose's ObjectComparer](https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_32.png)

[(This page in English)](Property-Value-Comparison-Customization)

Como seguramente ya le es familiar, esta biblioteca compara los valores de propiedades usando objetos `IComparer`.  Para la mayoría de los casos y los tipos de datos más comunes, .Net Framework provee implementaciones apropiadas.  Inclusive puede proveer implementaciones apropiadas para tipos de datos definidos por el usuario siempre y cuando el tipo de datos implemente la interfaz `IComparable`.

Sin embargo hay ocaciones que pueden necesitar una comparación personalizada.  Por ejemplo, es posible que una propiedad de interés es de un tipo de datos que no implementa `IComparable`, o que el algoritmo de comparación por defecto no es apropiado para su situación particular.

Para estos casos se pueden crear implementaciones personalizadas de `IComparer` y darlas a los objetos comparadores para su utilización.  La rutina de comparación puede buscar por objetos `IComparer` personalizados registrados ya sea con el objeto comparador mismo, o con el `Scanner`.

Proveer un `IComparer` personalizado es muy sencillo.  Simplemente codifique la clase y luego provea una instancia de dicha clase ya sea al `Scanner` o al mismo objeto comparador de objetos.

## Paso 1:  Crear un IComparer Personalizado

```c#
//Un comparador que elimina los tiempos antes de comparar.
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

## Paso 2:  Registrar el IComparer Personalizado

Puede hacerses directamente con el `Scanner`:

```c#
Scanner.RegisterGlobalComparerForType(typeof(DateTime), new CustomDateComparer());
```

O puede dársele al mismo objeto comparador de objetos, ya sea usando [configuración de comparador de interfaz fluida](Fluent-Interface-Comparer-Configuration-es) o directamente usando la colección `Comparers`.

```c#
//Configuración de Comparador de Interfaz Fluida:
ObjectComparer oc = ComparerConfigurator.Configure<PurchaseOrder>()
    .AddComparer<DateTime>(new CustomDateComparer())
    .CreateComparer();

//Usando directamente la colección Comparers:
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
oc.Comparers.Add(typeof(DateTime), new CustomDateComparer());
```
