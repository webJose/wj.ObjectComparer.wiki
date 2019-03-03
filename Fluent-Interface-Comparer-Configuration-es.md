# Configuración de Comparador de Interfaz Fluida ![webJose's ObjectComparer](https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_32.png)

[(This page in English)](Fluent-Interface-Comparer-Configuration)

Una de las maneras disponibles para la personalización de la comparación de objetos por proiedad es utilizar un objeto de configuración de comparador.  Este objeto está diseñado con [interfaz fluida](https://es.wikipedia.org/wiki/Interfaz_fluida) en mente para simplificar su uso.

**IMPORTANTE:**  Este tipo de configuración es *local*.  Esto quiere decir que la configuración hecha a través del objeto de configuración de comparador se almacena localmente dentro de dich objeto y no afecta los datos de configuración almacenados en el almacenamiento del escáner.  Objetos comparadores de objetos creados con el objeto de configuración usarán los valores configurados a través de este método.  Cualquier configuración hecha a través de este método no persistirá globalmente de ninguna manera y no afecta la creación de otros objetos comparadores de objetos.

Es posible que sea necesario una configuración específica en un lugar específico de una aplicación, pero que se necesite otra configuración en el resto de la aplicación.  Para satisfacer este requerimiento, esta biblioteca provee un objeto de configuración de comparador que puede usarse para configurar dichos comparadores con configuración diferente a la que está almacenada en el almacenamiento del escáner.

**PRECAUCIÓN:**  Un objeto de configuración de comparador permite la creación de objetos comparadores para tipos de datos que no han sido registrados en el almacenamiento del escáner.  Esto lo logra de manera interna solicitando al escáner escanear el tipo de datos, pero sin solicitarle al escáner que guarde los datos recolectados en su almacenamiento.  Esto significa que el crear el objeto de configuración de comparador para tipos de datos que no han sido previamente escaneados incurrirá en un detrimento en el desempeño de la aplicación.  Si el objeto de configuración de comparador es (re)creado a menudo, entonces la aplicación sufrirá.  Por lo tanto, la recomendación es siempre registrar todos los tipos de datos de antemano con el escáner.  Véase [configuración por atributos](Attributed-Configuration-es) para los detalles de cómo registrar (escanear) un tipo de datos.

## Crear un Objeto de Configuración de Comparador

La clase `ComparerConfigurator` provee los métodos necesarios para crear estos objetos de configuración.  El primer paso es decidir los tipos que serán comparados.  Dependiendo de los tipos, así se utiliza la sobrecarga apropiada:

```c#
//Para crear un objeto de configuración para un comparador que compara objetos del mismo tipo:
var configSame = ComparerConfigurator.Configure<PurchaseOrder>();
//Para crear un objeto de configuración para un comparador que compara objetos de diferente tipo:
var configDiff = ComparerConfigurator.Configure<PurchaseOrder, PurchaseOrderVM>();
```

**IMPORTANTE:**  Aunque no es necesario registrar previamente los tipos de datos con el escáner, siempre es recomendado hacerlo para evitar problemas de desempeño.  Un objeto de configuración de comparador no almacenará ninguna información en el almacenamiento del escáner, pero ciertamente lo usará si está disponible.

**CONSECUENCIA:**  Debido a que el objeto comparador de objetos copia los datos del almacenamiento del escáner, todo dato copiado vendrá pre-configurado con la configuración hecha globalmente usando [configuración por atributos](Attributed-Configuration-es) o [configuración de tipo de interfaz fluida](Fluent-Interface-Type-Configuration-es).  Si esto representa mucho trabajo para "limpiar" los mapas de propiedades heredados y demás, pase `true` al método `ComparerConfigurator.Configure()` para re-escanear el tipo ignorando todos los mapas de propiedades y atributos para ignorar.

```c#
//Para crear un objeto de configuración para un comparador que compara objetos del mismo tipo:
var configSame = ComparerConfigurator.Configure<PurchaseOrder>(true);
//Para crear un objeto de configuración para un comparador que compara objetos de diferente tipo:
var configDiff = ComparerConfigurator.Configure<PurchaseOrder, PurchaseOrderVM>(true);
```

## Métodos de Configuración

**NOTA:**  Debido a que el objeto de configuración de comparador está ligado desde el primer paso a dos tipos de datos, todas las modificaciones aplicarán únicamente para los tipos de datos fuente y blanco especificados.

Si desea ignorar una propiedad durante la rutina de comparación por propiedad solamente ejecute el método `IgnoreProperty()`.  El nombre de la propiedad se especifica escribiendo una expresión LINQ.

Similarmente, si se necesita mapear una propiedad, ejecute el método `MapProperty()`.  Los nombres de propiedades en la fuente y el blanco se especifican escribiendo una expresión LINQ.

Finalmente, si se necesita un comparador personalizado, puede ejecutar el método `AddComparer()` con un objeto que implemente la interfaz `IComparer`.  Este tema no está cubierto en esta página, así que si desea saber más acerca de los comparadores personalizados de valores de propiedad, vea la página [Personalización de la Comparación de Valores de Propiedades](Property-Value-Comparison-Customization-es).

## Ejemplo Completo

En el siguiente ejemplo se provee la configuración para comparadores de objetos que pueden comparar objetos de tipo `PurchaseOrder` y `PurchaseOrderVM`.

Una vez que todo el código de configuración se ha especificado, se ejecuta el método `CreateComparer()` para instanciar el objeto comparador de objetos.

```c#
ObjectComparer oc = ComparerConfigurator.Configure<PurchaseOrder, PurchaseOrderVM>()
    .IgnoreProperty(src => src.Id)
    .MapProperty(src => src.CreatedOn, dst => dst.SubmissionDate)
    .MapProperty(src => src.ModifiedOn, dst => dst.ModifiedDate)
    .AddComparer<DateTime>(new CustomDateComparer())
    .CreateComparer();
```

Para más información acerca de la rutina de comparación y los resultados de comparación vea [Interpretación del Resultado de la Comparación de una Propiedad](Property-Comparison-Result-Interpretation-es) y [Personalización de la Comparación de Valores de Propiedades](Property-Value-Comparison-Customization-es).