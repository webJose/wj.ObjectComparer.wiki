# Interpretación del Resultado de la Comparación de una Propiedad ![webJose's ObjectComparer](https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_32.png)

[(This page in English)](Property-Comparison-Result-Interpretation)

A veces lo más probable es que esté al menos curioso acerca del resultado de comparar dos valores de propiedad individuales, y a veces solamente estará interesado en el juicio general de igual/diferente.  Existen métodos `Compare()` para cada caso en la clase `ObjectComparer`.

Existen dos sobrecargas del método `Compare()`:  Una que retorna el juicio general como un valor Booleano que toma opcionalmente una colección donde se almacenan los resultados individuales de comparación de propiedades, y otro que retorna una colección de resultados de comparación de propiedades individuales, pero retorn el juicio general usando un parámetro de **salida**.  Ambos ejecutan la misma exacta rutina de comparación, y existen meramente para su confort.

## Juicio General

Ambas sobrecargas del método `Compare()` proveen una manera de obtener este valor:

```c#
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
bool isDifferent = oc.Compare(op1, op2);
//O:
var results = oc.Compare(op1, op2, out isDifferent);

//De cualquier manera, la variable isDifferent contiene el valor Booleano deseado.
```

Una vez que se ha obtenido el resultado en el ejemplo de arriba, la variable `isDifferent` contiene el juicio general:  Será `True` si al menos una comparación de propiedad arrojó un valor `ComparisonResult.NotEqual`; de otra manera será `False`.  Para información detallada, lea la sección intitulada [La Propiedad Result](#La-Propiedad-Result).

## Resultados Individuales de Comparación de Propiedades

Puede obtenerese los resultados individuales de comparación de propiedades si así se desea.  Ambas sobrecargas de `Compare()` son capaces de proveer una colección de objetos `PropertyComparisonResult`.

```c#
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
ICollection<PropertyComparisonResult> resultsInList = new List<PropertyComparisonResult>();
bool isDifferent = oc.Compare(op1, op2, resultsInList);
//O:
PropertyComparisonResultCollection results = oc.Compare(op1, op2, out isDifferent);
```

**Consejo:**  Use el primero si le beneficia obtener los resultados inyectados directamente en una colección existente, pero si no el último si no tiene una colección existente dónde guardar los resultados o si quiere una colección que pueda acceder al resultado de una propiedad usando el nombre de la propiedad.

### La Clase PropertyComparisonResult

Esta clase representa el resultado de comparación de una propiedad individual.  Contiene varias propiedades útiles que ayudan a identificar errores de valor o conversión potenciales al igual que permite entender por qué el resultado de la comparación resultó de la manera que resultó.

| Propiedad | Descripción |
|----------|-------------|
| Result | Un valor enumerado que describe ricamente el resultado de la comparación. |
| Property1 | Un objeto `PropertyComparisonInfo` que revela la información de tipo que se usó para la propiedad en el primer (fuente) objeto. |
| Property2 | Un objeto `PropertyComparisonInfo` que revela la información de tipo que se usó para la propiedad en el segundo (blanco) objeto. |
| Value1 | El valor de la propiedad fuente obtenido y utilizado en la comparación. |
| Value2 | El valor de la propiedad blanco obtenido y utilizado en la comparación. |
| MapUsed | Un objeto `PropertyMap` que la rutina de comparación decidió utilizar. |
| Exception | Si la comparación del valor o la conversión a texto arrojan una excepción por cualquier razón, dicha excepción estará disponible a través de esta propiedad. |

En código de producción, el 99% del tiempo estará interesado solamente en la propiedad `Result`, y tal vez en la propiedad `Exception`.

#### La Propiedad Result

Esta es la pieza de información más importante en el objeto de resultado de comparación individual de propiedades.  Es un valor enumerado que puede ser una combinación de los siguientes valores definidos individualmente:

| Nombre del Valor | Valor Numérico | Descripción |
|------------|---------------|-------------|
| Undefined | 0x0 | Solamente definido para los propósitos de comparación e inicialización.  No tiene significado en el contexto de la rutina de comparación y nunca debería aparecer en la propiedad `Result`. |
| PropertyNotFound | 0x1 | Se agrega a la propiedad `Result` si la propiedad en cuestión (una propiedad del objeto fuente) no se encuentra en el objeto blanco. |
| Equal | 0x2 | Se agrega a la propiedad `Result` si `Value1` y `Value2` se juzgan como iguales. |
| NotEqual | 0x4 | Se agrega a la propiedad `Result` si `Value1` y `Value2` se juzgan como diferentes. |
| LessThan | 0xC | Se agrega a la propiedad `Result` si `Value1` se juzga como más pequeño que `Value2`.  Este valor contiene el valor `NotEqual`. |
| GreaterThan | 0x14 | Se agrega a la propiedad `Result` si `Value1` se juzga como más grande que `Value2`.  Este valor cotiene el valor `NotEqual`. |
| PropertyIgnored | 0x20 | Se agrega a la propiedad `Result` si configuración de tipo o un mapa de propiedad están presentes para ignorar la propiedad. |
| StringCoercion | 0x1000 | Se agrega a la propiedad `Result` si los valores de las propiedades (almacenados en `Value1` y `Value2`) fueron convertidos a texto antes de ser comparados.  Vea [Coerción a Texto](String-Coercion-es) para más información. |
| Exception | 0x2000 | Se agrega a la propiedad `Result` si se arroja una excepción.  Véase los valores siguientes. |
| StringCoercionException | 0x6000 | Se agrega a la propiedad `Result` si se arroja una excepción durante la coerción de un valor de propiedad a texto. |
| ComparisonException | 0xA000 | Se agrega a la propiedad `Result` si se arroja una excepción durante la comparación de los valores de la propiedad. |
| NoComparer | 0x4000 | Se agrega a la propiedad `Result` si el tipo de datos de la propiedad no implementa `IComparable` y no se ha provisto una implementación personalizada de `IComparer`. |

De todos estos valores, solamente algunos son combinados con otros, y algunos nunca son combinados con otros.  Los valores que nunca son combinados con otros son:  `PropertyNotFound` y `PropertyIgnored`.  Esto quiere decir que se puede utilizar el operador `==` para comprobarlos:

```c#
ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
var results = oc.Compare(po1, po2, out bool _);
PropertyComparisonResult pcr = results[nameof(PurchaseOrder.Total)];
if (pcr.Result == ComparisonResult.PropertyIgnored) { ... }
```

Existe una excepción "práctica" a la lista de valores anterior.  Si usted está seguro que no ocurrirá la coerción a texto para una propiedad, entonces también puede usarse el operador `==` para comprobar los valores `LessThan` y `GreaterThan`.

Para todos los demás valores debe usarse el operador bit a bit AND.

**Consejo:**  El operador bit a bit AND *puede* usarse con los valores `LessThan` y `GreaterThan` si todo lo que se necesita saber es si los valores son diferentes, esto porque estos valores contienen el valor `NotEqual`:

```c#
if ((pcr.Result & ComparisonResult.NotEqual) == ComparisonResult.NotEqual)
{
    //El valor real del resultado puede ser LessThan, GreaterThan o inclusive NotEqual + NoComparer.
}
```

Si examináramos el algoritmo de comparación podríamos extraer las combinaciones exactas posibles, pero no es realmente necesario para probar exhaustivamente la propiedad `Result` por cualquier valor necesario.  Simplemente use el opearador bit a bit AND para comprobar la presencia de cualquiera de estos valores.

```c#
if ((pcr.Result & ComparisonResult.Equal) == ComparisonResult.Equal)
{
    //Los valores son iguales.
}
if ((pcr.Result & ComparisonResult.NotEqual) == ComparisonResult.NotEqual)
{
    //Los valores son diferentes.
}
if ((pcr.Result & ComparisonResult.StringCoercion) == ComparisonResult.StringCoercion)
{
    //Los valores fueron convertidos a texto antes de ser comparados.
}
if ((pcr.Result & ComparisonResult.Exception) == ComparisonResult.Exception)
{
    //Ocurrió una excepción.  La excepción se encuentra en pcr.Exception.
    //Para averiguar si la excepción ocurrió durante la coerción a texto o durante la comparación del valor, vea abajo.
}
if ((pcr.Result & ComparisonResult.NoComparer) == ComparisonResult.NoComparer)
{
    //El tipo de dato de la propiedad no es comparable y no se ha proviso una implementación personalizada de IComparer.
}
```

Si recuerda correctamente, recordará que la rutina de comparación usa objetos `IComparer` para determinar la comparación.  Para cualquier tipo de datos, .Net Framework intentará obtener uno basado en la implementación de `IComparable` del tipo de datos.  Si no existe dicha implementación, la rutina de comparación no podrá determinar inequidad, y probará equidad como acción por defecto.  Esto significa que el resultado será `ComparisonResult.Equal` o `ComparisonResult.NotEqual`, y honrará la implementación de `IEquatable` del tipo de datos si existe, y si no, caerá en la acción por defecto de probar igualdad de referencia para tipos que son clases o igualdad de campos para tipos que son structs.  Una vez que la rutina de comparación ha determinado que los valores no pueden compararse por inequidad, el valor `ComparisonResult.NoComparer` será incluido.  Esto significa que `ComparisonResult.Equal` podría aparecer solo o combinado con `ComparisonResult.NoComparer`, pero `ComparisonResult.NotEqual` nunca aparecerá solo y siempre será parte de `ComparisonResult.LessThan` o `ComparisonResult.GreaterThan`, o será combinado con `ComparisonResult.NoComparer`.

Guau, eso fue bastante, creo yo.  Ojalá y no haya sido una explicación demasiado compleja.

Finalmente, hablemos de `StringCoercionException` y `ComparisonException`.  Su único propósito es apuntar exactamente dónde en el proceso de comparación se encontró una excepción.  Actualmente el algoritmo solamente atrapa excepciones en dos puntos:  Coerción a Texto y Comparación.  Estos valores de enumeración simplemente existen para proveer esta información.  Los valores contienen el valor `Exception`, así que si lo único que le interesa es si hubo o no una excepción, lo mejor sería que simplemente pruebe por el valor `Exception`.