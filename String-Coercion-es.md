# Coerción a Texto ![webJose's ObjectComparer](https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_32.png)

[(This page in English)](String-Coercion)

La rutina de comparación por propiedad en esta biblioteca es bastante flexible.  Esta flexibilidad se debe en parte a la **Coerción a Texto**.  Coerción a Texto es el proceso de convertir un valor de una propiedad del tipo de datos que es a texto llamando al método `ToString()` de los valores de propiedad.  Esto pasa automáticamente si las propiedades pareadas (mapeadas) difieren en su tipo de datos de retorno.  También puede pasar contra pedido si existe un mapa de propiedad que solicita explícitamente la coerción a texto.

Cada vez que sucede la coerción a texto, sucede antes de intentar comparar los valores de las propiedades.  Esto significa que cada vez que sucede la coerción a texto, el `IComparer` de texto es usado y el valor de la propiedad `Result` del objeto `PropertyComparisonResult` correspondiente se combina con el valor `ComparisonResult.StringCoercion`.  Para comprender a fondo el valor en la propiedad `PropertyComparisonResult.Result`, vea la sección [La Propiedad Result](Property-Comparison-Result-Interpretation-es#La-Propiedad-Result).

## Solicitando Coerción a Texto

Para forzar la conversión de valores de propiedades a texto antes de su comparación, puede usarse [configuración por atributos](Attributed-Configuration-es), [configuración de tipo de interfaz fluida](Fluent-Interface-Type-Configuration-es) o [configuración de comparador de interfaz fluida](Fluent-Interface-Comparer-Configuration-es).  El objetivo se logra definiendo un mapa de propiedad configurado específicamente para esta tarea.

```c#
//Usando configuración por atributos:
public class PurchaseOrder
{
    //Para la comparación de órdenes de compra con órdenes de compra.
    [PropertyMap(typeof(PurchaseOrder), PropertyMapOperation.MapToProperty, nameof(OrderDate),
    ForceStringValue = true, FormatString = "yyyyMMdd", TargetFormatString = "yyyyMMdd")]
    public DateTime OrderDate { get; set; }
}

//Usando configuración de tipo de interfaz fluida:
Scanner.ConfigureType<PurchaseOrder>().ForType<PurchaseOrder>()
    .MapProperty(src => src.OrderDate, dst => dst.OrderDate, true, "yyyyMMdd", "yyyyMMdd");

//Usando configuración de comparador de interfaz fluida:
ObjectComparer oc = ComparerConfigurator.Configure<PurchaseOrder>()
    .MapProperty(src => src.OrderDate, dst => dst.OrderDate, true, "yyyyMMdd", "yyyyMMdd")
    .CreateComparer();
```

Los textos `"yyyyMMdd"` son cadenas de formato:  Una para el valor de la propiedad fuente y una para el valor de la propiedad blanco.  Son opcionales y solamente funcionan para los tipos de datos de propiedades que implementan la interfaz `IFormattable`, como el tipo de datos `DateTime`.  El uso de cadenas de formato es útil para tipos de datos "similares" porque pueden usarse para "estandarizar" la salida.

**NOTA:**  La coerción a texto de valores puede atrapar excepciones durante el proceso.  Si esto sucede, la excepción será recolectada y el valor de la propiedad `PropertyComparisonResult.Result` hará notar el hecho apropiadamente.