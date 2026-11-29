- [3. Anatomía de un componente: plantilla, estado y comportamiento](#3-anatomía-de-un-componente-plantilla-estado-y-comportamiento)
  - [3.1. La plantilla: marcado Razor con C# dentro](#31-la-plantilla-marcado-razor-con-c-dentro)
  - [3.2. El estado: los datos que hacen reaccionar al componente](#32-el-estado-los-datos-que-hacen-reaccionar-al-componente)
  - [3.3. El comportamiento: eventos, métodos y ciclo de vida](#33-el-comportamiento-eventos-métodos-y-ciclo-de-vida)
  - [3.4. El renderizado: por qué se vuelve a pintar](#34-el-renderizado-por-qué-se-vuelve-a-pintar)
  - [3.5. Parámetros, directivas y bloque de código](#35-parámetros-directivas-y-bloque-de-código)
  - [3.6. Dependencias inyectadas en la plantilla](#36-dependencias-inyectadas-en-la-plantilla)
  - [3.7. Buenas prácticas](#37-buenas-prácticas)
  - [3.8. Reto: da vida al estado de tu cliente de Funkos](#38-reto-da-vida-al-estado-de-tu-cliente-de-funkos)
    - [3.8.1. Contexto](#381-contexto)
    - [3.8.2. Modelo de datos](#382-modelo-de-datos)
    - [3.8.3. Retos](#383-retos)



# 3. Anatomía de un componente: plantilla, estado y comportamiento

> 💡 **Punto de partida:** Cuando pulsas "Me gusta" en una foto de Instagram, la estampa se pinta en rojo y el contador sube, sin que la página se mueva. Ese gesto es un componente entero en acción: lo que se ve (la plantilla), lo que recuerda (el estado) y lo que hace al pulsar (el comportamiento). En este punto desmontas un componente por dentro para que sepas de qué está hecho cada uno de sus tornillos.

En este punto aprenderás a reconocer las tres partes de cualquier componente, a mover sus datos con el ciclo de vida, a entender por qué se vuelve a pintar y cómo evitar que pinte de más, y a declararle parámetros, directivas y servicios.

**Objetivos de aprendizaje:**

- Identificar plantilla, estado y comportamiento en un componente real
- Nombrar los métodos del ciclo de vida y decir cuál se usa para qué
- Explicar qué desencadena un repintado y cómo evitar pintadas inútiles
- Declarar parámetros, directivas y bloque de código en un componente
- Pedir servicios con `@inject` sin crearlos dentro de la plantilla

> 📝 **Nota:** seguimos con ProductosApp: los componentes de este punto pintan su catálogo a partir del repositorio en memoria, con el dominio de siempre.

Un componente se abre en tres partes que se distinguen a la vista: la plantilla, que es lo que se ve; el estado, que es lo que recuerda; y el comportamiento, que es lo que hace. Las tres viven en el mismo fichero y ninguna funciona sin las otras. ¿Qué sería de una plantilla que nunca cambia, de un estado que nadie lee o de un botón sin manejador? Este es el mapa antes de entrar:

| Parte | Qué es | Dónde vive | Sin ella, la pieza... |
|---|---|---|---|
| **Plantilla** | El marcado Razor con HTML, expresiones y directivas | La parte de arriba del `.razor` | No se ve nada |
| **Estado** | Los campos que la pieza recuerda mientras vive | El bloque `@code` | Pintaría siempre lo mismo |
| **Comportamiento** | Manejadores de eventos y ciclo de vida | Los métodos del bloque `@code` | Nada cambiaría al pulsar |

```mermaid
graph TD
    A["La plantilla<br/>lo que se ve"] --> D["Al pintarse<br/>sale el marcado"]
    B["El estado<br/>lo que recuerda"] -->|"si cambia"| E["El motor repinta<br/>la pieza"]
    C["El comportamiento<br/>lo que hace"] -->|"eventos y ciclo de vida"| B
    E --> A
    D --> F["El marcado en el DOM"]

    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#607D8B,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#607D8B,color:#fff
```

## 3.1. La plantilla: marcado Razor con C# dentro

La plantilla es la parte que se ve: HTML con expresiones, directivas y estructuras de control encima. Lo que escribes ahí no es un texto que se copia tal cual, sino una receta que el componente convierte en marcado cada vez que se pinta.

```razor
@* Components/ListadoProductos.razor, la plantilla *@
@if (productos is null)
{
    <p><em>Cargando el catálogo...</em></p>
}
else if (productos.Count == 0)
{
    <p>No hay productos que enseñar.</p>
}
else
{
    <ul class="listado">
        @foreach (var p in productos)
        {
            <li>
                @p.Nombre <span>@p.Precio.ToString("N2") EUR</span>
            </li>
        }
    </ul>
}
```

Dentro de la plantilla puedes usar las mismas estructuras de la unidad anterior: `@if` con sus llaves, `@foreach` con su colección y expresiones `@algo` que se resuelven en cada pintada. Las llaves son de C#, no de HTML: equivocarte de una es el error que más rápido se aprende.

| Sintaxis | Qué hace en la plantilla |
|---|---|
| `@expresion` | Escribe el valor de una expresión C# en el marcado |
| `@if` / `@else` | Decide qué trozo de marcado existe esta vez |
| `@foreach` | Repite el bloque por cada elemento de una colección |
| `@code { }` | Declara la clase de la pieza: estado y comportamiento |
| `@* comentario *@` | Comentario Razor que no llega al HTML |

📌 **Ejemplo real:** YouTube. Toda la rejilla de recomendaciones son las mismas tarjetas pintadas muchas veces con datos distintos: la plantilla es una, los productos que la rellenan cambian en cada hueco.

> 💡 **Consejo:** si el editor te subraya la plantilla rara, mira primero el equilibrio de llaves y paréntesis de C#: el marcado HTML casi nunca es el culpable.

## 3.2. El estado: los datos que hacen reaccionar al componente

El estado es el conjunto de datos que la pieza recuerda mientras vive: sus campos y propiedades. No es una costumbre, es el combustible del repintado: cuando el estado cambia, la plantilla se dibuja otra vez con los valores nuevos.

```razor
@* El estado de ListadoProductos: lo que la pieza recuerda *@
@code {
    private List<Producto>? productos;   // los datos que enseña
    private bool soloNovedades;          // la decisión que recuerda
}
```

El estado vive en la instancia del componente: cada pieza de la pantalla tiene el suyo, y cuando la pieza se quita de la escena, su estado se va con ella. Guardar en el estado lo que ya está guardado en otra parte solo abre la puerta a que los dos se desincronicen.

| Es estado | No es estado |
|---|---|
| El filtro que el usuario activó | La lista entera del repositorio |
| El texto que llevas escrito en el buscador | El precio, que lo pone el producto |
| Si la tarjeta está desplegada o cerrada | El nombre del servidor de imágenes |

📌 **Ejemplo real:** Spotify. El reproductor recuerda qué canción suena, a qué volumen está y si está en silencio: tres piezas de estado que, al moverse, cambian la barra de progreso y el icono del altavoz sin que nadie pinte nada a mano.

> ⚠️ **Advertencia:** el estado no sobrevive a la recarga de la página ni al cierre de la pestaña. Si algo tiene que aguantar de verdad (la sesión, el carrito), se guarda en el sitio que corresponde, que es asunto de los puntos 12 y siguientes.

## 3.3. El comportamiento: eventos, métodos y ciclo de vida

El comportamiento son los métodos de la pieza: los manejadores que se ejecutan cuando algo pasa y los métodos del ciclo de vida que el framework llama por su cuenta. Los primeros los llamas tú con un evento; los segundos, el motor de Blazor.

```razor
@* El comportamiento: manejadores y ciclo de vida en el mismo bloque *@
@code {
    protected override async Task OnInitializedAsync()
    {
        // Se ejecuta UNA vez, al crearse el componente
        await Task.Delay(300);                 // en un proyecto real: await repositorio...
        productos = RepositorioProductos.ObtenerTodos();
    }

    private void Filtrar() => soloNovedades = !soloNovedades;

    // La plantilla lo usa así: <button @onclick="Filtrar">Solo novedades</button>
}
```

Los métodos del ciclo de vida son pocos y cada uno tiene su momento. Esta es la tabla que conviene tener de memoria:

| Método | Cuándo lo llama el motor | Para qué se usa |
|---|---|---|
| `OnInitialized` / `OnInitializedAsync` | Una vez, al crear la pieza | Cargar los datos la primera vez |
| `OnParametersSet` / `OnParametersSetAsync` | Cada vez que llegan parámetros | Reaccionar a lo que manda el padre |
| `OnAfterRender` / `OnAfterRenderAsync` | Después de cada pintado | Trabajar con el DOM o con JavaScript; recibe `firstRender` |
| `Dispose` | Cuando la pieza se quita de la escena | Desuscribirse y cerrar temporizadores |

```mermaid
flowchart TD
    A["La pieza se crea"] --> B["OnInitialized"]
    B --> C["Primer pintado"]
    C --> D["OnAfterRender con firstRender"]
    D --> E{"¿Algo cambia?"}
    E -->|"Llegan parámetros"| F["OnParametersSet"]
    E -->|"Cambia su estado"| G["Vuelve a pintarse"]
    F --> G
    G --> H["OnAfterRender otra vez"]
    H --> E
    E -->|"Se quita de la escena"| I["Dispose"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#FF9800,color:#fff
    style G fill:#4CAF50,color:#fff
    style H fill:#FF9800,color:#fff
    style I fill:#f44336,color:#fff
```

Si la pieza se suscribe a algo (una conexión, un temporizador, un servicio que avisa), esa suscripción se levanta en el arranque y se cierra en `Dispose`. Olvidar el `Dispose` es la fuga de memoria clásica de un componente.

```razor
@* La pieza se declara capaz de limpiar tras de sí *@
@implements IDisposable

@code {
    private System.Timers.Timer? temporizador;

    protected override void OnInitialized()
        => temporizador = new System.Timers.Timer(1000);

    public void Dispose() => temporizador?.Dispose();
}
```

📌 **Ejemplo real:** AulaChat. La pantalla del chat suscribe su store al crearse y desuscribe al quitarse: por eso, al cambiar de pestaña de la aplicación, no quedan avisos llegando a una pantalla que ya no existe.

> 🔧 **Truco:** si no sabes si una pieza está entrando y saliendo de la escena, pon un punto de interrupción en `OnInitialized` y en `Dispose` y ejecuta el proyecto en modo depuración desde Rider.

## 3.4. El renderizado: por qué se vuelve a pintar

Blazor no vuelve a mandar la página entera: convierte la plantilla en un árbol de marcado, lo compara con el anterior y solo toca el DOM en lo que ha cambiado. Ese ciclo es el corazón de toda la unidad, y tiene un nombre: el repintado. ¿Y quién avisa de que toca pintar? El propio motor, al terminar cualquier manejador: lo ves en el diagrama.

```mermaid
graph TD
    A["Algo cambia el estado<br/>manejador, parámetro o temporizador"] --> B["Blazor lo detecta<br/>y vuelve a renderizar la pieza"]
    B --> C["Calcula el árbol nuevo<br/>comparándolo con el anterior"]
    C --> D["Solo lo que ha cambiado<br/>TOCA EL DOM"]
    D --> E["El resto se queda<br/>en su sitio"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#607D8B,color:#fff
```

El motor lo hace solo: al terminar un manejador, pinta. Y lo hace en lote: si en un mismo manejador cambias tres campos, pinta una vez al final, no tres. Solo hay que pedirle un pintado a mano cuando el cambio viene de fuera de un manejador.

```csharp
// El repintado a mano, para cuando el aviso llega de otro sitio
private void Refrescar() => StateHasChanged();
```

> ⚠️ **Advertencia:** llamar a `StateHasChanged()` tras cada línea de un manejador es ruido: el pintado ya viene al terminar. Y si cambias estado dentro de `OnAfterRender`, te metes en un bucle: pintas, eso cambia, vuelves a pintar, y así sin parar.

📌 **Ejemplo real:** Instagram. El contador de likes sube porque el componente cambia su número y se repinta una sola vez: el DOM solo recibe el texto nuevo del contador, no la tarjeta entera.

> 💡 **Consejo:** antes de preocuparte por el rendimiento, deja que el repintado haga el suyo: está optimizado para comparar árboles pequeños. La optimización llega cuando hayas medido, que es el asunto del punto 18.

## 3.5. Parámetros, directivas y bloque de código

Una pieza se declara con tres piezas de declaración: sus parámetros (lo que puede recibir), sus directivas (lo que le dices que haga o que sea) y su bloque `@code` (su clase por dentro).

```razor
@* TarjetaProducto.razor: las piezas de declaración *@
<article class="tarjeta @Clase">
    <h3>@Titulo</h3>
    <p>@Descripcion</p>
</article>

@code {
    [Parameter, EditorRequired]
    public string Titulo { get; set; } = default!;

    [Parameter]
    public string? Descripcion { get; set; }

    [Parameter]
    public string? Clase { get; set; }
}
```

`[Parameter]` convierte la propiedad en un dato que puede entrar desde quien monta la pieza; `[EditorRequired]` avisa en desarrollo si alguien se olvida de pasarla. La relación completa entre el que manda y el que recibe, con sus avisos de evento, es el asunto entero del punto 04.

Las directivas son palabras clave con arroba que mandan en la plantilla. Estas son las que vas a ver:

| Directiva | Para qué |
|---|---|
| `@page` | Da dirección (ruta) a la página |
| `@layout` | Fija la maqueta de la página |
| `@rendermode` | Enciende el modo de la pantalla (punto 02) |
| `@implements` | Hace que la pieza cumpla una interfaz, como `IDisposable` |
| `@attribute` | Pone un atributo en la clase generada, como `[StreamRendering]` |
| `@inject` | Pide un servicio (apartado siguiente) |

📌 **Ejemplo real:** Pinterest. Cada tarjeta de la rejilla recibe su imagen y su título como parámetros desde el componente padre: la misma clase con otros datos dibuja la rejilla entera.

> 💡 **Consejo:** el bloque `@code` es una clase normal: si crece más de lo que cabe en pantalla, mueve la lógica a un fichero de código por detrás (un `.razor.cs` parcial) y deja la plantilla limpia.

## 3.6. Dependencias inyectadas en la plantilla

Un componente no debe ir buscando datos por su cuenta ni crear lo que necesita: lo pide. El pedido se hace con `@inject`, que es la forma Razor de la inyección de dependencias que ya usaste en los servicios de la unidad anterior.

```razor
@* Components/BuscadorProductos.razor: pide, no crea *@
@inject IRepositorioProductos Repositorio

@code {
    private List<Producto> resultados = [];

    protected override void OnInitialized()
        => resultados = Repositorio.ObtenerTodos();
}
```

Primero se registra el servicio en `Program.cs`, con `builder.Services` de toda la vida; después se pide en la plantilla con su interfaz y su nombre. La pieza nunca ve la implementación, solo el contrato, y eso es lo que permite sustituirla por una falsa cuando la probemos sin servidor.

> ⚠️ **Advertencia:** `@inject` crea la propiedad por ti, pero no el objeto: si el servicio no está registrado en el contenedor, la aplicación falla al arrancar, no al pintar. El registro es responsabilidad del arranque.

📌 **Ejemplo real:** Netflix. Cuando una tarjeta enseña "porque viste X", no calcula la recomendación: la pide a su servicio. Por eso mismo se puede probar esa tarjeta con otro servicio que devuelva cualquier cosa, sin tocar la plantilla.

> 💡 **Consejo:** si la pieza necesita cinco servicios, casi siempre está haciendo el trabajo de otra pieza o de un servicio intermedio: la inyección es la señal de que alguien está centralizando lógica.

## 3.7. Buenas prácticas

- **Una responsabilidad por pieza**: si la plantilla hace tres trabajos distintos, son tres componentes que se prueban por separado
- **Estado lo mínimo**: guarda solo lo que cambia; lo demás se deriva en la propia plantilla
- **Limpia lo que suscribas**: todo lo que se abre en `OnInitialized` se cierra en `Dispose`
- **Pide servicios, no los crees**: `@inject` con interfaz, registro en el arranque
- **No pintes a mano sin motivo**: el motor pinta al terminar el manejador; `StateHasChanged` solo llegando de fuera
- **Cuidado con el bucle en `OnAfterRender`**: si cambia estado desde ahí, el pintado se dispara solo; para y repiensa el diseño

## 3.8. Reto: da vida al estado de tu cliente de Funkos

> Monta la pieza que pinta tus figuras con estado propio, ciclo de vida completo y limpieza de recursos, y comprueba que todo ocurre sin que la página se recargue.

### 3.8.1. Contexto

**Paso 0:** en papel, dibuja la pieza que vas a hacer: qué se ve (plantilla), qué recuerda (estado) y qué botones tiene (comportamiento). El repositorio en memoria del punto 01 sigue siendo la fuente de datos, y la guía de comandos es la del punto 00.

### 3.8.2. Modelo de datos

| Propiedad | Tipo | Obligatorio |
|-----------|------|:-----------:|
| `id` | int | Sí (autogenerado) |
| `nombre` | string | Sí |
| `categoria` | string | Sí |
| `anio` | int | Sí |
| `precioReferencia` | decimal | Sí |
| `imagen` | string? | No |
| `etiquetas` | List\<string\>? | No |
| `activo` | bool | Sí |
| `esNovedad` | bool | Sí |

### 3.8.3. Retos

1. **En papel primero:** termina el dibujo de la pieza y escribe al lado qué tres cosas va a recordar su estado
2. Crea `Components/TarjetaFunko.razor` con su plantilla: nombre, categoría, precio y un `badge` de novedad que solo aparezca con `@if` cuando `esNovedad` sea cierto
3. Dale un estado propio: un `bool favorito` y un botón `@onclick` que lo cambie; comprueba con **F12** que al pulsar cambia el marcado y que **no** se genera ninguna petición de documento nueva
4. Carga los datos en `OnInitializedAsync` desde el repositorio en memoria y enseña `Cargando...` mientras, con el `@if` de la plantilla; comprueba que el texto de carga solo aparece una vez
5. Añade a la pieza `@implements IDisposable` con un temporizador de un segundo que incremente un contador de visitas de la tarjeta; comprueba que al navegar a otra página el temporizador se cierra (punto de interrupción en `Dispose` o lógica de prueba visible)
6. Comprueba que la página responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Haz que el `badge` de favoritos se pinte con una expresión C# en la plantilla en lugar de con un `@if` duplicado
- Añade un segundo botón que filtre el listado del padre y observa en el depurador el orden de `OnInitialized` de cada pieza

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Plantilla** | El marcado Razor con `@if`, `@foreach` y expresiones que se dibuja en cada pintada |
| **Estado** | Los datos que la pieza recuerda mientras vive; al cambiar, obliga a repintar |
| **Comportamiento** | Manejadores de eventos y métodos del ciclo de vida que el motor llama por su cuenta |
| **Renderizado** | Árbol nuevo contra árbol anterior: solo cambia el DOM lo que cambió |
| **Declaración** | `[Parameter]` para lo que entra, directivas para lo que manda, `@code` para su clase |
| **Comprobado** | Tarjeta con `badge` por `@if`, carga en `OnInitializedAsync` y `Dispose` cerrando el temporizador; consola sin errores y página **200** |

**¿Qué viene después?**

En el siguiente punto abrimos la comunicación: cómo el padre le pasa datos al hijo, cómo el hijo le avisa al padre y cómo se monta una interfaz entera con piezas que se hablan.
