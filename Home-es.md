# wj.ObjectComparer Wiki ![webJose's ObjectComparer](https://github.com/webJose/wj.ObjectComparer/blob/master/Logo_32.png)

[(This page in English)](Home)

## Contenido

1. [Introducción](#Introducción)
2. [Cómo Trabaja](#Cómo-Trabaja)
3. [Ejemplos Rápidos](#Ejemplos-Rápidos)
4. [Información Adicional](#Información-Adicional)

## Introducción

¡Bienvenid@!  Esta es una biblioteca capaz de comparar objetos del mismo tipo o de tipos completamente diferentes propiedad por propiedad con el fin de obtener información de **inequidad** (menor que, igual, o mayor que).  La biblioteca permite mapeos de propiedad personalizados así como implementaciones de `IComparer` personalizadas para los tipos de datos de las propiedasdes.  También permite ignorar una propiedad para los propósitos de comparación bajo una variedad de escenarios.

## Cómo Trabaja

### Paso 0 Opcional:  Configuración por Atributos

Lo mejor es entender el proceso básico antes de hablar de este paso.  Por favor continúe con el siguiente paso y una vez que haya comprendido cómo funciona esta biblioteca, vuelva y lea más acerca de [Configuración por Atributos](Attributed-Configuration-es).

### Paso 1:  Escaneo de Tipos de Datos

El descubrimiento de propiedades se basa en *Reflexión*.  Como reflexión es costoso, esta biblioteca *no* ejecutará código basado en reflexión automáticamente.  Usted está en control de qué se escanea (ver abajo) y cuándo.  Este es el primer paso y es obligatorio.

Existen tres maneras de iniciar el escaneo.  **Escaneo**, también conocido como **Registro**, es el proceso de obtener información de propiedades para un tipo de dato específico (como una clase o struct).  Un objeto no puede tomar parte en el proceso de comparación a menos que su tipo de datos haya sido escaneado.  El **Escaneo** es un proceso sincronizado y contiene información de tipos de datos durante el ciclo de vida completo de una aplicación.  Suele realizarse al inicio de una aplicación, pero por supuesto, usted como desarrollador, es libre de colocar las llamadas en cualquier parte que le parezca prudente, siempre y cuando se ejecuten *antes* de la comparación de objetos.

El escaneo recolectará las siguientes piezas de información:

* La lista de propiedades definidas en el tipo de datos.
* Una lista de mapas de propiedades que han sido especificados para cualquier propiedad que haya sido marcada con el atributo `PropertyMapAttribute`.
* La opción *Ignorar Propiedad* por cada propiedad marcada con el atributo `IgnoreForComparisonAttribute`.
* Otra información importante de las propiedades, como por ejemplo el tipo de retorno de las propiedades.

Una vez que se han escaneado todos los tipos de datos involucrados, pueden realizarse comparaciones.

El escaneo, o registro, se produce cuando:

* [Un tipo de datos es registrado explícitamente con el escáner](Attributed-Configuration-es)
* [Un tipo de datos ha sido configurado vía código usando configuración de tipo de interfaz fluida](Fluent-Interface-Type-Configuration-es)
* [Un objeto de configuración de comparador es usado para configurar un objeto comparador de objetos localmente usando configuración de comparador de interfaz fluida](Fluent-Interface-Comparer-Configuration-es)

### Paso 2 Opcional:  Personalizar la Comparación de los Valores de las Propiedades

Este paso es opcional pero valioso.  Como se mencionó en la **Introducción**, la comparación de propiedades produce resultados de **inequidad**.  ¿Qué quiere decir esto?  Quiere decir que los valores de las propiedades son comparados entre sí de una forma que es posible saber no solamente si los valores son iguales o no, sino que también si un valor se considera **menos (o más)** que el otro.  Esto es posible porque la comparación de los valores de propiedades se realiza usando implementaciones de la interfaz `IComparer`.

Existen dos maneras de proveer esta funcionalidad para los tipos de datos definidos por el usuario que se usan como tipos de propiedad:  El tipo de datos puede implementar `IComparable`, o puede proveerse un objeto personalizado que implemente `IComparer`.  Puede leer todo acerca de este tema en la página [Personalización de la Comparación de Valores de Propiedades](Property-Value-Comparison-Customization-es).

### Paso 3:  Comparación de Objetos

Una vez que los tipos de datos involucrados en la comparación han sido escaneados, es tiempo de realizar la comparación de objetos.  Este es un proceso realmente simple.  Solamente debe crearse una instancia de la clase `ObjectComparer` especificand los tipos de datos de los objetos a comparar.  Luego se ejecuta cualquiera de las sobrecargas del método `Compare()` dependiendo de sus necesidades.

La rutina de comparación produce un valor Booleano que sumariza la comparación:  Será `True` si al menos la comparación de una de las propiedades resulta en el valor `ComparisonResult.NotEqual`; de otro modo el valor será `False`.

Adicionalmente, las sobrecargas de `Compare()` son capaces de retornar una colección de objetos de tipo `PropertyComparisonResult`.  Existirá uno de estos objetos por cada propiedad encontradas en el objeto que se pasa en primer lugar al método `Compare()`.  Este primer objeto se le conoce como objeto fuente; el segundo objeto se le conoce como objeto blanco.  Las propiedades encontradas en el objeto blanco que no tienen correspondencia en el objeto fuente no producirán objetos de este tipo.

Cada uno de estos objetos de resultado contienen información relevante acerca de la comparación realizada incluyendo cualquier mapa de propiedad utilizado, y además una propiedad `Result` que contiene la pieza de información más importante:  Cómo resultó la comparación de los valores de las propiedades.  Para aprender más acerca de cómo interpretar este valor, refiérase a la página [Interpretación del Resultado de la Comparación de una PropiedadProperty](Property-Comparison-Result-Interpretation-es).

## Ejemplos Rápidos

### Comparar un DTO y un Modelo-Vista en Prueba Unitaria

Este ejemplo es una prueba unitaria que tiene como objetivo asegurar que el mapeador de objetos en uso en una aplicación incluye todas las propiedades.  Lo genial de esto es que las propiedades no tienen que agregarse o removerse de la lista de aserciones conforme la aplicación evoluciona.  El escaneo del tipo de datos siempre encontrará el conjunto de propiedades más actual para ambos tipos de datos.  Esto quiere decir que la prueba unitaria automáticamente se actualiza a sí misma para incluir todas las propiedades con sus modificaciones de tipo, adiciones y remociones.

```c#
[Test]
[Description("Se asegura que el modelo-vista de Person se llena correctamente vía, por ejmplo, AutoMapper.")]
public void TestPersonDtoToPersonVMMapping()
{
    //Arrange.
    Scanner.RegisterType<PersonDto>();
    Scanner.RegisterType<PersonVM>();
    PersonDto dto = DtoHelpers.CreatePersonDto();
    ObjectComparer oc = ObjectComparer.Create<PersonVM, PersonDto>();
    //Cargar la configuración del mapeador de objetos de la aplicación.
    LoadAutoMapperConfig();
    //Crear el mapeador de objetos.
    var autoMapper = CreateAutoMapper();

    //Act.
    PersonVM vm = autoMapper.Map<PersonVM>(dto);

    //Assert.
    bool isDifferent = oc.Compare(vm, dto);
    isDifferent.Should().BeFalse(); //Aquí se está utilizando FluentAssertions.
}
```

### Comparación de Dos Modelos para Determinar Cambios Vía la Interfaz de Usuario

Este ejemplo muestra cómo pueden usarse los resultados individuales de comparación para seguir los cambios de un registro de base de datos (representado por un objeto modelo) en un servicio web REST.  El registro, sólo por diversión, será una orden de compra.  El model tiene la propiedad `Total` que representa el monto total de dinero que representa la orden de compra.  Si el monto está incrementando, entonces un correo electrónico de aprobación es generado y la propiedad `Status` se cambia a **Esperando la Aprobación de Gerencia**.

```c#
public IActionResult SavePurchaseOrder(PurchaseOrder order, CancellationToken cancelToken)
{
    //Obtener la versión guardada de la orden de compra.
    PurchaseOrder currentState = Repository.GetPurchaseOrder(order.Id);
    //Comparar la orden entrante con la guardada.
    ObjectComparer oc = ObjectComparer.Create<PurchaseOrder>();
    var results = oc.Compare(order, currentState, out bool isDifferent);
    if (isDifferent)
    {
        //Registrar los cambios en la bitácora.
        foreach (PropertyComparisonResult pcr in results)
        {
            Logger.Information($"{pcr}"); //PropertyComparisonResult tiene un bonito ToString() personalizado.
        }
        if (results[nameof(PurchaseOrder.Total)].Result == ComparisonResult.GreaterThan)
        {
            //El total de la orden de compra se incrementó.  Solicitar aprobación de gerencia.
            order.Status = OrderStatus.AwaitingManagersApproval;
            SendManagerApprovalEmail(order, results);
        }
        //Guarder el registro.
        Repository.SavePurchaseOrder(order);
    }
    return Response.Ok(order);
}
```

Si desea saber más acerca de los resultados de comparación de propiedades, vea [esta página del wiki](Property-Comparison-Result-Interpretation-es).

## Información Adicional

Usualmente es siempre necesario personalizar la comparación de propiedasdes.  La personalización permite ya sea mapear una propiedad a otra de nombre diferente, o ignorar una propiedad.  Existe más de una manera de hacer esto:

* [Configuración por Atributos](Attributed-Configuration-es)
* [Configuración de Tipo de Interfaz Fluida](Fluent-Interface-Type-Configuration-es)
* [Configuración de Comparador de Interfaz Fluida](Fluent-Interface-Comparer-Configuration-es)

También puede controlar la implementación del objeto `IComparer` que se utiliza para un tipo de dato específico de propiedad.  Vea [Personalización de la Comparación de Valores de Propiedades](Property-Value-Comparison-Customization-es).