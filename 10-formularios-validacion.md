- [10. Formularios y validación cliente/servidor en tiempo real](#10-formularios-y-validación-clienteservidor-en-tiempo-real)
  - [10.1. El formulario de componentes y sus campos](#101-el-formulario-de-componentes-y-sus-campos)
  - [10.2. Validación en el cliente](#102-validación-en-el-cliente)
  - [10.3. Validación en el servidor, que es la que cuenta](#103-validación-en-el-servidor-que-es-la-que-cuenta)
  - [10.4. Mensajes, resumen y foco](#104-mensajes-resumen-y-foco)
  - [10.5. Subida de ficheros con el campo de archivo](#105-subida-de-ficheros-con-el-campo-de-archivo)
  - [10.6. Actualización en tiempo real del estado del formulario](#106-actualización-en-tiempo-real-del-estado-del-formulario)
  - [10.7. Buenas prácticas](#107-buenas-prácticas)
  - [10.8. Reto: da de alta tus Funkos con validación en vivo](#108-reto-da-de-alta-tus-funkos-con-validación-en-vivo)
    - [10.8.1. Contexto](#1081-contexto)
    - [10.8.2. Modelo de datos y sus reglas](#1082-modelo-de-datos-y-sus-reglas)
    - [10.8.3. Retos](#1083-retos)



# 10. Formularios y validación cliente/servidor en tiempo real

> 💡 **Punto de partida:** Estás rellenando el alta de una dirección en Amazon y, mientras escribes, los campos van marcándose y el cursor te empuja al siguiente sin que envíes nada. Cuando algo falla, el aviso aparece pegado al campo, no en una ventana aparte. Ese formulario que se entera de lo que haces mientras lo rellenas es el que vas a montar en componentes: el de la casa, con su validación en el cliente y en el servidor, y con sus mensajes donde se leen.

En este punto aprenderás el formulario de los componentes y sus campos, la validación corriendo donde vive el componente, por qué la del servidor sigue mandando, cómo se colocan los mensajes y el foco, cómo subir ficheros con su límite y cómo mantener el estado del formulario en vivo mientras se escribe.

**Objetivos de aprendizaje:**

- Montar un `EditForm` con los campos `Input*` y sus validaciones de atributo
- Explicar dónde corre la validación en cada arquitectura y por qué el servidor manda
- Colocar mensajes por campo, resumen general y llevar el foco al primer error
- Subir un fichero con `InputFile` respetando tamaño y tipo, en cliente y en servidor
- Reflejar el estado del formulario en vivo con el `EditContext`

> 📝 **Nota:** seguimos con ProductosApp: el alta y la edición de la unidad anterior vuelven aquí como formularios de componente, con los mismos modelos y los mismos atributos de siempre.

## 10.1. El formulario de componentes y sus campos

El formulario de la casa es `EditForm`: envuelve cualquier marcado de formulario, valida con los atributos del modelo y solo deja enviar cuando todo cuadra. Los campos van con sus componentes `Input*`, que saben enlazar y avisar a la vez.

```razor
@* Components/AltaProducto.razor, el formulario de la casa *@
<EditForm Model="modelo" OnValidSubmit="Guardar">
    <DataAnnotationsValidator />

    <div class="campo">
        <label>Nombre</label>
        <InputText @bind-Value="modelo.Nombre" />
        <ValidationMessage For="@(() => modelo.Nombre)" />
    </div>

    <div class="campo">
        <label>Precio</label>
        <InputNumber @bind-Value="modelo.Precio" />
        <ValidationMessage For="@(() => modelo.Precio)" />
    </div>

    <button type="submit">Guardar</button>
</EditForm>

@code {
    private ProductoForm modelo = new();

    private void Guardar() => Repositorio.Añadir(modelo.ToEntity());
}
```

Las tres piezas tienen oficio fijo: `DataAnnotationsValidator` conecta la validación de atributos, `ValidationMessage` pone el aviso junto a su campo y `OnValidSubmit` solo dispara el guardado cuando la validación pasa. Si envías con errores, `OnValidSubmit` no se ejecuta ni una vez.

Cada tipo de campo tiene su componente:

| Campo del formulario | Componente |
|---|---|
| Texto corto | `InputText` |
| Texto largo | `InputTextArea` |
| Número | `InputNumber` |
| Fecha | `InputDate` |
| Sí/no | `InputCheckbox` |
| Desplegable | `InputSelect` |
| Fichero | `InputFile` (apartado 10.5) |

📌 **Ejemplo real:** Amazon al guardar una dirección nueva. Cada campo se rellena con su componente, cada error sale bajo su campo y el botón "Guardar" solo actúa cuando la dirección está completa: el mismo patrón que montas aquí.

> 💡 **Consejo:** los atributos de validación son los mismos de siempre (`[Required]`, `[StringLength]`, `[Range]`): si tu modelo ya validaba en la unidad anterior, aquí sigue validando sin tocar una línea del modelo.

## 10.2. Validación en el cliente

La validación no es una llamada al servidor: es tu modelo, con sus atributos, comprobándose allí donde corre el componente. En modo WebAssembly corre en el navegador; en modo servidor corre en el servidor, pero en los dos casos antes de que tus datos lleguen a la lógica de guardado, y sin recargar nada.

```csharp
// El modelo de formulario, con los mismos atributos de siempre
public class ProductoForm
{
    [Required(ErrorMessage = "El nombre es obligatorio")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "El nombre va de 2 a 100 caracteres")]
    public string Nombre { get; set; } = "";

    [Range(0.01, 9999.99, ErrorMessage = "El precio debe ser positivo")]
    public decimal Precio { get; set; }
}
```

El recorrido de un envío es este, y es el mismo en las dos casas:

```mermaid
flowchart TD
    A["El usuario pulsa Guardar"] --> B["EditForm valida<br/>con el EditContext"]
    B --> C{"¿Algo falla?"}
    C -->|"Sí"| D["Mensajes junto a sus campos<br/>NO SE ENVÍA NADA"]
    C -->|"No"| E["OnValidSubmit se ejecuta"]
    E --> F["Tu lógica guarda"]
    D --> G["El usuario corrige<br/>y vuelve a intentarlo"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#f44336,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#4CAF50,color:#fff
    style G fill:#FF9800,color:#fff
```

📌 **Ejemplo real:** El registro de Spotify. Te dice que la contraseña es corta mientras sigues tecleando, sin mandar nada a nadie: la validación vive en tu navegador dentro de la propia página.

> ⚠️ **Advertencia:** la validación del cliente es comodidad, no seguridad. Quien quiera saltársela lo hará (F12, peticiones a mano, como ya viste en la unidad anterior): por eso el apartado siguiente no es opcional.

> 📝 **Nota:** novedad desde .NET 10: `builder.Services.AddValidation()` con el atributo `[ValidatableType]` en el modelo añade validación de objetos anidados y colecciones por generadores de código, lista para la compilación AOT. Los atributos que ya conoces siguen siendo la vía normal.

Y en .NET 11 se añade una tercera casa que ya no pide permiso: la validación en el navegador **sin modo interactivo**. En static SSR, si el formulario lleva `DataAnnotationsValidator` y el modelo usa los atributos `DataAnnotations` de siempre, el marco convierte esos atributos en comprobaciones que ejecuta el propio navegador. El aviso sale al vuelo, sin ida y vuelta al servidor, sin JavaScript escrito a mano y sin instalar ningún paquete: el formulario sigue siendo puro servidor, pero el primer aviso lo pinta el cliente.

```razor
@* Static SSR: sin @rendermode, y la validación ya salta en el navegador *@
<EditForm Model="modelo" OnValidSubmit="Guardar">
    <DataAnnotationsValidator />
    <InputText @bind-Value="modelo.Nombre" />
    <ValidationMessage For="@(() => modelo.Nombre)" />
    <button type="submit">Guardar</button>
</EditForm>
```

Las tres condiciones se cumplen a la vez para que esto funcione: el componente del formulario está en static SSR (sin `@rendermode`), el formulario incluye `DataAnnotationsValidator` y el modelo usa atributos `DataAnnotations`. Lo único que no viene de serie son las reglas personalizadas: esas sí necesitan su configuración de JavaScript para que el navegador sepa comprobarlas. Y sigue valiendo la advertencia de arriba: esto es comodidad, no seguridad; la validación del servidor del apartado siguiente es la que corta de verdad.

## 10.3. Validación en el servidor, que es la que cuenta

Si los datos se guardan, alguien los valida en el servidor antes de guardarlos. No es desconfianza: es que en el navegador manda quien lo usa, y ese puede saltarse cualquier comprobación. La regla es la misma que en la unidad anterior, y aquí se cumple en las tres arquitecturas.

```mermaid
flowchart LR
    A["Modo cliente<br/>WebAssembly"] -->|"valida (comodidad)"| B["El navegador"]
    A -->|"valida (obligatorio)"| C["Tu API"]
    D["Modo servidor"] -->|"valida todo"| E["El servidor,<br/>cliente y guardado<br/>en el mismo sitio"]
    F["Estático + API"] -->|"solo aquí"| C

    style A fill:#FF9800,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#f44336,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#607D8B,color:#fff
```

En tu API, el mismo modelo se comprueba otra vez antes de tocar nada, y los errores vuelven con su código:

```csharp
// En la API: la misma regla, otra vez, antes de guardar
if (!ModelState.IsValid)
{
    return UnprocessableEntity(ModelState);
}
```

Y como acordaste en la unidad anterior, una validación de reglas y datos que no cumple el formato responde **422** con sus detalles, no un 400 genérico.

| Dónde vive la lógica | Quién valida | Si el cliente se salta la validación |
|---|---|---|
| **Modo cliente + API** | El navegador (comodidad) y la API (obligatorio) | La API la para |
| **Modo servidor** | El servidor, en el mismo proceso | No hay cliente que saltarse |
| **Estático + API** | Solo la API | La API la para |

📌 **Ejemplo real:** Tu banco. El formulario te avisa al instante de todo, pero la operación se autoriza y se comprueba en el servidor aunque le cambies los números con F12: la comodidad es tuya, la decisión es suya.

> 💡 **Consejo:** comparte el modelo entre cliente y servidor (las mismas clases, como viste en el apartado 1.6): una sola definición de "qué es un precio válido" y la misma respuesta en los dos lados.

## 10.4. Mensajes, resumen y foco

Un error de formulario tiene que estar en tres sitios a la vez: junto al campo (para saber cuál), en el resumen de arriba (para verlo de un vistazo) y en el foco del cursor (para poder corregirlo sin buscar).

| Pieza | Dónde va | Para qué |
|---|---|---|
| `ValidationMessage` | Junto a su campo | El error del campo que se está mirando |
| `ValidationSummary` | Arriba del formulario | Todos los errores de un golpe |
| Foco con `FocusAsync` | Primer campo con error | Corregir sin mover el ratón |

```razor
@* El resumen arriba y el foco al primer campo, cuando ya está pintado *@
<EditForm Model="modelo" OnValidSubmit="Guardar">
    <DataAnnotationsValidator />
    <ValidationSummary class="resumen-errores" />
    <InputText @ref="campoNombre" @bind-Value="modelo.Nombre" />
    <button type="submit">Guardar</button>
</EditForm>

@code {
    private ProductoForm modelo = new();
    private ElementReference campoNombre;
    private bool hayErrores;

    // El foco se pide cuando el campo ya se ha pintado con su error,
    // es decir, después del repintado, no antes
    protected override async Task OnAfterRender(bool primerPintado)
    {
        if (hayErrores)
        {
            hayErrores = false;
            await campoNombre.FocusAsync();
        }
    }

    private void Guardar() => Repositorio.Añadir(modelo.ToEntity());
}
```

📌 **Ejemplo real:** Google, cuando te registras con el correo duplicado: el aviso sale pegado al campo y el cursor ya está ahí esperando a que lo corrijas. Tres gestos, ningún menú.

> 🔧 **Truco:** el `ValidationMessage` va dentro del campo; el `ValidationSummary`, fuera del `EditForm`. Si el resumen no aparece, casi siempre has puesto el resumen dentro de una etiqueta que lo oculta.

> ⚠️ **Advertencia:** el foco es interactividad pura: con prerender, el primer pintado ocurre en el servidor y ahí no hay foco que dar. Por eso el aviso se pide en `OnAfterRender`, que es cuando el campo ya vive en el navegador.

## 10.5. Subida de ficheros con el campo de archivo

Los ficheros entran por `InputFile`, que sustituye al `type="file"` de toda la vida y trae consigo el archivo ya leído como flujo, con su nombre, su tipo y su tamaño.

```razor
@* La imagen del alta, con su límite en cliente *@
<InputFile OnChange="CargarImagen" accept="image/*" />

@if (error is not null)
{
    <p class="aviso">@error</p>
}

@code {
    private string? error;
    private IBrowserFile? imagen;

    private async Task CargarImagen(InputFileChangeEventArgs e)
    {
        var fichero = e.File;

        if (fichero.Size > 5_000_000)
        {
            error = "La imagen no puede pasar de 5 MB";
            return;
        }

        error = null;
        imagen = fichero;

        // Y de aquí, como flujo: await using var flujo = fichero.OpenReadStream(...);
        await Task.CompletedTask;
    }
}
```

Las comprobaciones de siempre de la unidad anterior siguen en pie, y ahora tienen doble casa:

| Regla | En el componente (comodidad) | En el servidor (obligatorio) |
|---|---|---|
| **Tamaño** | El `Size` del `IBrowserFile` antes de leer | Tu límite real al recibir el fichero |
| **Tipo** | El `ContentType` del archivo | La extensión y la cabecera que llegan |
| **Nombre** | El navegador lo pone | El nombre que se guarda se genera, no se copia |

> ⚠️ **Advertencia:** `InputFile` tiene un límite de lectura por defecto: si el fichero es más grande, hay que ampliarlo con `maxAllowedSize` en el `OpenReadStream`. Y recuerda que ese límite protege la memoria de tu proceso, no al servidor: la comprobación de recepción sigue siendo suya.

📌 **Ejemplo real:** LinkedIn, al subir el currículum: te avisa del tamaño antes de enviar y, si pasa, te dice hasta cuánto puede pesar. El aviso primero, el envío después.

> 💡 **Consejo:** si el fichero es grande, trabaja con su flujo (lo lees una vez y lo escribes donde vaya); cargarlo entero a memoria es como guardar la mudanza en el pasillo.

## 10.6. Actualización en tiempo real del estado del formulario

Lo que hace especial a este formulario es que se entera de todo mientras escribes. El mecanismo es el `EditContext`: el contexto que `EditForm` crea, que conoce cada campo, su valor y su estado de validación, y que avisa cada vez que un campo cambia.

```razor
@* Un estado del formulario que se actualiza mientras se teclea *@
<EditForm EditContext="contexto" OnValidSubmit="Guardar">
    <DataAnnotationsValidator />
    <InputText @bind-Value="modelo.Nombre" />
    <InputNumber @bind-Value="modelo.Precio" />
    <button type="submit">Guardar</button>
</EditForm>

<p>@estado</p>

@code {
    private ProductoForm modelo = new();
    private EditContext contexto = default!;
    private string estado = "Nada rellenado todavía";

    protected override void OnInitialized()
    {
        contexto = new EditContext(modelo);
        contexto.OnFieldChanged += (_, _) =>
        {
            var total = 2;
            var correctos = contexto.GetValidationMessages().Count() == 0 ? total : total - 1;
            estado = $"{correctos} de {total} campos listos";
            InvokeAsync(StateHasChanged);
        };
    }

    private void Guardar() => Repositorio.Añadir(modelo.ToEntity());
}
```

Y el circuito completo, de la tecla al aviso, es este:

```mermaid
graph LR
    A["El usuario teclea"] --> B["@bind escribe<br/>en el modelo"]
    B --> C["El EditContext<br/>avisa: OnFieldChanged"]
    C --> D["Valida el campo<br/>y actualiza los mensajes"]
    D --> E["Tu resumen en vivo<br/>SE PINTA SOLO"]
    E --> A

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** El asistente de pago de cualquier tienda: los pasos se van marcando completados mientras rellenas, sin que envíes nada. Eso es un `EditContext` contando lo que falta.

> 💡 **Consejo:** el `EditContext` es para reflejar el estado, no para enviar: el envío es cosa de `OnValidSubmit`. Mezclar los dos oficios es como validar dentro del manejador de guardado, que ya sabes que llega tarde.

> 📝 **Nota:** si el evento `OnFieldChanged` llega desde fuera del bucle normal de eventos (una suscripción, un temporizador), el repintado se pide con `InvokeAsync(StateHasChanged)`, el mismo gesto que usaste con las stores del punto 12.

## 10.7. Buenas prácticas

- **`OnValidSubmit` siempre**: guardar con errores dentro no es una opción que se pueda activar
- **Un modelo, una verdad**: los mismos atributos validan en cliente y en servidor porque el modelo es el mismo
- **Comodidad en el cliente, obligación en el servidor**: las dos validaciones, nunca una sola
- **Mensaje junto al campo, resumen arriba, foco al error**: el error se paga donde se comete
- **Ficheros con límite en los dos lados**: `maxAllowedSize` para tu memoria, validación real en recepción
- **El estado en vivo refleja, no decide**: `OnFieldChanged` para pintar, `OnValidSubmit` para guardar

## 10.8. Reto: da de alta tus Funkos con validación en vivo

> Monta el alta de figuras con los componentes de formulario de la casa, sus avisos donde tocan y su validación en cliente y en servidor, con la imagen y su límite incluidos.

### 10.8.1. Contexto

**Paso 0:** en papel, dibuja el alta: todos sus campos, todos sus errores posibles y, junto a cada error, dónde se va a mostrar. El modelo es el de siempre y la guía de comandos, la del punto 00.

### 10.8.2. Modelo de datos y sus reglas

| Propiedad | Tipo | Regla (atributo) |
|-----------|------|------------------|
| `nombre` | string | `[Required]`, `[StringLength(100, MinimumLength = 2)]` |
| `categoria` | string | `[Required]` |
| `anio` | int | `[Range(1970, 2100)]` |
| `precioReferencia` | decimal | `[Range(0.01, 9999.99)]` |
| `imagen` | fichero | Tamaño máximo 5 MB, solo imagen |

### 10.8.3. Retos

1. **En papel primero:** termina el dibujo del alta con sus errores y sus mensajes; eso va al README
2. Crea `ProductoForm` con los atributos de la tabla; son los mismos que ya validabas en la unidad anterior
3. Monta el `EditForm` con `DataAnnotationsValidator`, `InputText`, `InputNumber` y su `ValidationMessage` por campo; comprueba que un campo vacío muestra su mensaje y que el botón no llega a ejecutar `OnValidSubmit`
4. Añade `ValidationSummary` arriba y comprueba con **F12** que resumen y mensajes dicen lo mismo del mismo campo
5. Cuenta el estado en vivo (`"N de M campos listos"`) con `EditContext.OnFieldChanged`; comprueba que el contador se mueve mientras escribes, **sin enviar nada** y sin peticiones nuevas en **Network**
6. Valida el envío inválido y comprueba en **Network** que **no se ha generado ninguna petición**: la validación se comió el envío en el cliente
7. En el punto de guardado, aplica la regla otra vez: si tu cliente guarda en su repositorio en memoria, extrae la comprobación a una clase compartida; si hay API, comprueba que un dato inválido responde **422**
8. Añade el campo de imagen con `InputFile` y su límite de 5 MB: comprueba que un fichero mayor devuelve tu mensaje y que el servidor, además, valida su tipo en recepción
9. Comprueba que el alta válida responde **200** (o redirige correctamente) y que la consola del navegador está sin errores

**Puntos extra:**

- Lleva el foco al primer campo con error con `ElementReference.FocusAsync()` y comprueba que el cursor aterriza donde toca
- Prueba la validación anidada con `AddValidation()` y `[ValidatableType]` en un modelo con una lista dentro

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **`EditForm`** | El formulario de la casa: valida con atributos y solo deja enviar con `OnValidSubmit` |
| **Campos `Input*`** | Cada tipo de campo con su componente, enlazando y avisando |
| **Dónde se valida** | Donde vive el componente, y siempre otra vez en el servidor antes de guardar |
| **Mensajes y foco** | `ValidationMessage` junto al campo, `ValidationSummary` arriba, foco con `FocusAsync` |
| **`InputFile`** | Ficheros como flujo, con límite en cliente y validación real en recepción |
| **`EditContext`** | El que se entera de cada cambio y sostiene el estado en vivo del formulario |
| **Comprobado** | Envío inválido sin petición en **Network**; resumen y mensajes coincidentes; contador en vivo moviéndose al teclear; 422 en la API o clase compartida; imagen mayor de 5 MB rechazada; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto el navegador sigue mandando: llamar a JavaScript desde tu C#, que JavaScript llame a tu componente, y traer librerías del mundo del frontend sin salir de C#.
