- [2. Del Razor al componente: el modelo unificado de Blazor en .NET 11](#2-del-razor-al-componente-el-modelo-unificado-de-blazor-en-net-11)
  - [2.1. Razor en páginas y controladores frente a Razor en componentes](#21-razor-en-páginas-y-controladores-frente-a-razor-en-componentes)
  - [2.2. El modelo unificado: un solo proyecto, varios modos](#22-el-modelo-unificado-un-solo-proyecto-varios-modos)
  - [2.3. Modalidades de interactividad por página y por componente](#23-modalidades-de-interactividad-por-página-y-por-componente)
  - [2.4. Qué cambia en el proyecto: arranque, prerender y scripts](#24-qué-cambia-en-el-proyecto-arranque-prerender-y-scripts)
  - [2.5. Cuándo elegir cada modo](#25-cuándo-elegir-cada-modo)
  - [2.6. Buenas prácticas](#26-buenas-prácticas)
  - [2.7. Reto: monta tu cliente de Funkos en el modelo unificado](#27-reto-monta-tu-cliente-de-funkos-en-el-modelo-unificado)
    - [2.7.1. Contexto](#271-contexto)
    - [2.7.2. Decisiones de modo](#272-decisiones-de-modo)
    - [2.7.3. Retos](#273-retos)



# 2. Del Razor al componente: el modelo unificado de Blazor en .NET 11

> 💡 **Punto de partida:** Cuando reservas un vuelo en Ryanair, la página de búsqueda se pinta y no se mueve más; el asistente de pago, en cambio, reacciona a cada paso sin despegar el cursor de la pantalla. Son dos pantallas de la misma web con dos niveles de vida distintos. En .NET 11 eso no se resuelve con dos proyectos, sino con una sola aplicación que decide página a página. En este punto ves cómo el Razor que ya conoces acaba en componentes y cómo el modelo unificado reparte los modos.

En este punto aprenderás a distinguir el Razor de páginas y controladores del Razor de componentes, a reconocer los cuatro modos de render del modelo unificado de .NET 11, a poner la etiqueta que enciende la interactividad página a página, y a leer el arranque, el prerender y el script que recibe el navegador.

**Objetivos de aprendizaje:**

- Explicar qué cambia de una página Razor o de una vista MVC a un componente
- Nombrar los cuatro modos de render y decir qué hace cada uno
- Poner `@rendermode` en una página y en el uso de un componente
- Reconocer el arranque de una Blazor Web App y el papel del script de Blazor
- Elegir modo para una pantalla concreta con la tabla del apartado 2.5

> 📝 **Nota:** el lenguaje no cambia: las mismas expresiones `@if` y `@foreach` que escribiste en la unidad anterior siguen sirviendo. Lo que cambia es dónde vive el fichero y quién lo ejecuta.

## 2.1. Razor en páginas y controladores frente a Razor en componentes

El Razor es un lenguaje de plantillas que mezcla HTML con C#, y ese mismo lenguaje se usa en tres sitios distintos. En la unidad anterior lo usaste detrás de una petición: llega el navegador, el servidor ejecuta y devuelve la respuesta. El componente no funciona así: no hay petición detrás, hay estado.

Así vivía el Razor en páginas Razor Pages:

```cshtml
@* Pages/Index.cshtml: una petición entra, una respuesta sale *@
@page
@model IndexModel

<h1>Bienvenido</h1>
<p>Última visita: @Model.UltimaVisita</p>
```

```csharp
// Pages/Index.cshtml.cs: el PageModel que atiende esa petición
public class IndexModel : PageModel
{
    public DateTime UltimaVisita { get; private set; }

    public void OnGet() => UltimaVisita = DateTime.Now;
}
```

Y así vive el mismo Razor en un componente: la pieza entera es la clase, y cuando algo cambia dentro, se vuelve a pintar sola.

```razor
@* Components/Saludo.razor: sin petición detrás, con su propio ciclo de vida *@
<p>Hola @Nombre, llevas @visitas visitas.</p>

@code {
    [Parameter] public string Nombre { get; set; } = "";

    private int visitas;

    protected override void OnInitialized() => visitas++;
}
```

El bloque `@code` es la diferencia grande: en la página, la lógica vivía en un fichero aparte (el `PageModel` o el controlador); en el componente, la lógica y la plantilla son la misma pieza. Los parámetros, el ciclo de vida y el bloque de código los ves enteros en el punto 03.

| | Página Razor o vista MVC | Componente |
|---|---|---|
| **Qué hay detrás** | Una petición HTTP | Un estado que sigue vivo |
| **Quién ejecuta la lógica** | El `PageModel` o el controlador | El propio componente |
| **Cuánto vive** | Lo que dura la petición | Lo que dura la aplicación |
| **Cuándo se vuelve a pintar** | En la siguiente petición | Cuando cambia su estado |
| **Su fichero** | `.cshtml` más su modelo | Un solo `.razor` |

```mermaid
graph LR
    A["El lenguaje Razor"] --> B["Páginas y vistas<br/>una petición, una respuesta"]
    A --> C["Componentes<br/>un estado, muchas pintadas"]
    B --> D["Se ejecutan<br/>y terminan"]
    C --> E["Se quedan vivos<br/>y se repintan"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#9C27B0,color:#fff
```

📌 **Ejemplo real:** Netflix. La ficha de la portada la escribe el servidor como documento cuando pides la página, mientras que el reproductor es una pieza viva que sigue respondiendo a cada tecla mientras miras: dos formas de usar el mismo marcado, con dos vidas distintas.

> 💡 **Consejo:** no hay que reaprender Razor. Si sabes escribir `@foreach` con su llave y su condición dentro, sabes escribir componentes; lo nuevo es la clase que hay detrás y su ciclo de vida.

## 2.2. El modelo unificado: un solo proyecto, varios modos

Antes de .NET 8 hacían falta proyectos distintos según dónde corriera la lógica: uno de Blazor Server, otro de Blazor WebAssembly. Desde .NET 8 hay un solo tipo de proyecto, la Blazor Web App, y en .NET 11 sigue siendo el único: dentro decides, pantalla a pantalla, dónde se ejecuta cada cosa.

| Modo | Dónde se ejecuta la interactividad | Cómo se paga | Nivel de esfuerzo |
|---|---|---|---|
| **Static SSR** | No hay: el servidor pinta y ya | Cada petición | Ninguno |
| **Interactive Server** | En el servidor, en una sesión viva | Mientras el usuario está dentro | Bajo |
| **Interactive WebAssembly** | En el navegador | Al cargar, con la descarga del programa | Alto al inicio |
| **Interactive Auto** | En el servidor primero y en el navegador después | Las dos cosas | Medio |

```mermaid
graph TD
    A["Una sola Blazor Web App<br/>dotnet new blazor"] --> B["Static SSR<br/>el servidor pinta y termina"]
    A --> C["Interactive Server<br/>la lógica vive en el servidor"]
    A --> D["Interactive WebAssembly<br/>la lógica baja al navegador"]
    A --> E["Interactive Auto<br/>empieza en servidor<br/>y sigue en el navegador"]
    C --> F["Cada modo se decide<br/>PÁGINA A PÁGINA"]
    D --> F
    E --> F
    B --> F

    style A fill:#607D8B,color:#fff
    style B fill:#607D8B,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Spotify. Su aplicación web mezcla pantallas que bastan con leer (la de inicio se pinta y no cambia) y pantallas donde el navegador trabaja solo (el reproductor, que reacciona sin esperar): cada pantalla pide el nivel de interactividad que necesita, no la aplicación entera.

> ⚠️ **Advertencia:** el modelo anterior sigue ahí, compilando. El código con `AddServerSideBlazor`, `MapBlazorHub` o `blazor.server.js` no está retirado en .NET 11, pero tampoco es la plantilla ni la vía recomendada: si ejecutas `dotnet new list blazor` solo salen dos plantillas, `blazor` y `blazorwasm`: la de Blazor Server y la de WebAssembly alojada ya no se crean. Un proyecto nuevo empieza por `dotnet new blazor`.

> 💡 **Consejo:** la plantilla arranca en modo servidor (`-int Server` es el valor por defecto) porque es el que menos pesa al cargar; cambiar de opinión después es cuestión de mover etiquetas, no de rehacer el proyecto.

## 2.3. Modalidades de interactividad por página y por componente

La etiqueta que enciende una pantalla es `@rendermode`. Puede ir en la página entera o en el uso de un componente suelto, y esa es la única diferencia entre las dos formas.

La plantilla trae el atajo de fábrica: `_Imports.razor` incluye el uso estático de `RenderMode`, así que en la página escribes el nombre del modo sin más.

```razor
@* Components/Pages/Counter.razor, con la forma que trae la plantilla *@
@page "/counter"
@rendermode InteractiveServer

<p>Contador: @actual</p>
<button @onclick="Sumar">Sumar</button>

@code {
    private int actual;

    private void Sumar() => actual++;
}
```

Y cuando el modo afecta solo a una pieza, la etiqueta va en el uso del componente, no en su fichero: así el mismo componente puede servir a pantalla estática en un sitio y a pantalla viva en otro.

```razor
@* El modo lo decide quien monta el componente *@
<ListaProductos @rendermode="RenderMode.InteractiveWebAssembly" />
```

| Dónde pones `@rendermode` | Qué se vuelve interactivo | Qué queda fuera |
|---|---|---|
| **En la página** | La página entera, con su maqueta | El resto de la aplicación |
| **En el uso de un componente** | Solo esa pieza y lo que monte dentro | La página que lo contiene |
| **En ningún sitio** | Nada: la pantalla es estática | Todo, que sigue pintándose en el servidor |

> ⚠️ **Advertencia:** en modo estático no existen los eventos en el navegador: un `@onclick` no dispara C# porque nadie está escuchando al otro lado. Si una pantalla necesita reaccionar al ratón, esa pantalla necesita un modo interactivo.

📌 **Ejemplo real:** Instagram. Tu perfil puede ser una página estática que el servidor escribe, mientras que la caja de comentarios es una pieza interactiva montada dentro: solo lo que escribe el usuario lleva interactividad.

> 💡 **Consejo:** la etiqueta no cambia el componente, cambia dónde corre. Por eso conviene escribir componentes sin preguntarse el modo y decidirlo después, en la página que los monta.

## 2.4. Qué cambia en el proyecto: arranque, prerender y scripts

Frente a un proyecto Razor Pages de la unidad anterior, la Blazor Web App cambia en tres sitios: el arranque de servicios, el HTML que recibe el navegador y lo que ocurre entre los dos.

El arranque registra los componentes y sus modos. Este es el `Program.cs` que crea la plantilla en .NET 11:

```csharp
// Program.cs, tal y como lo crea la plantilla de .NET 11
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

var app = builder.Build();

app.UseAntiforgery();
app.MapStaticAssets();
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

De esas líneas, `app.UseAntiforgery()` merece detenerse un momento: es la que hace que cada formulario del servidor salga con su token y que el endpoint compruebe el que vuelve en el POST. Desde .NET 11 no es prescindible: el endpoint de componentes ya no valida ni genera tokens por su cuenta, confía en el veredicto que registra el middleware. Si quitas esa línea, tus formularios SSR dejan de emitir tokens y sus envíos no se validan contra ellos; la protección automática de CSRF que la aplicación trae por defecto es una red distinta, montada para otro tipo de ataque, no un sustituto de los tokens.

El HTML sale del componente `App.razor`, que es la carcasa de la aplicación: dentro van la maqueta, las páginas y el script que arranca Blazor. Cada pieza del extracto tiene su oficio: `HeadOutlet` pinta las cabeceras que cada página declare, `Routes` resuelve la dirección, `ReconnectModal` avisa cuando se cae el circuito y `ResourcePreloader` le dice al navegador qué recursos bajarse en paralelo mientras llega el resto.

```razor
@* Components/App.razor, extracto de la carcasa *@
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8" />
    <base href="/" />
    <ResourcePreloader />
    <link rel="stylesheet" href="@Assets["app.css"]" />
    <HeadOutlet />
</head>
<body>
    <Routes />
    <ReconnectModal />
    <script src="@Assets["_framework/blazor.web.js"]"></script>
</body>
</html>
```

Ese `<ResourcePreloader />` merece una precisión en .NET 11: su oficio es avisar al navegador de qué descargar en paralelo mientras llega el resto de la página, pero desde .NET 11 solo emite esos avisos cuando la respuesta no viene de una navegación mejorada (la que verás en el punto 06, que cambia de pantalla sin recargar la página entera). Las páginas que alcanzas por esa vía no reciben la precarga implícita, así que no cuentes con que el CSS de la siguiente pantalla baje solo: si te importa el orden en que llegan las cosas, míralo en **F12** → **Network**.

Entre medias está el prerender: antes de que el cliente se levante, el servidor pinta la página con su contenido real. La página llega visible desde el primer momento y después, cuando entra el script, se vuelve interactiva. Es el orden que verás una y otra vez.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor

    N->>S: Pide la página
    S->>S: Pinta el componente (prerender)
    S-->>N: HTML con contenido + script de Blazor
    N->>N: Descarga el script y levanta el modo
    Note over N: La página deja de ser solo lectura
    N->>S: A partir de ahí, según el modo
    S-->>N: Solo lo que ha cambiado
```

En .NET 10 llegaron dos novedades que conviene conocer desde ya. La primera: el script del marco ya no es un fichero incrustado, es un recurso estático con su huella en la dirección, por eso la plantilla lo referencia con `@Assets[...]` y a veces la URL sale con un código pegado. La segunda: si necesitas que el estado sobreviva al prerender sin repetirse, existe el atributo `[PersistentState]` para declararlo.

> 💡 **Analogía:** entrar en una tienda: primero ves el escaparate ya montado (prerender), con las farolas y los precios puestos; después el dependiente se pone a atender (interactividad). Tú no esperas de pie en la acera a que abran.

> ⚠️ **Advertencia:** con el prerender encendido, el código de arranque del componente se ejecuta dos veces: una en el servidor y otra cuando el cliente se levanta. Lo que no deba repetirse (marcar un mensaje como leído, contar una visita) se guarda con cuidado o se protege con `[PersistentState]`.

> 🔧 **Truco:** si una pantalla llega sin que nada responda, abre **F12** y comprueba que el HTML trae el script de Blazor al final del `<body>`; si no está, el componente nunca se levantó.

> 📝 **Nota:** la plantilla ya sale en C# 15 y `net11.0`, con su página `NotFound.razor`, su `ReconnectModal` de reconexión y su `<ResourcePreloader />` de fábrica. Nada de eso hay que montarlo a mano.

📌 **Ejemplo real:** Pinterest. La rejilla de imágenes se ve enseguida porque el servidor la pinta al primer envío, y a los pocos segundos ya reacciona a tus clics: los dos tiempos del prerender conviviendo en la misma pantalla.

## 2.5. Cuándo elegir cada modo

Elegir modo es responder a tres preguntas: ¿la pantalla reacciona al usuario?, ¿cuántos usuarios a la vez?, ¿quién tiene que pagar la carga? Con esa conversación sobre la mesa, la tabla se lee sola.

| Modo | Úsalo cuando | Ojo con |
|---|---|---|
| **Static SSR** | La pantalla solo se lee: portadas, fichas, resultados | No hay eventos: no intentes poner botones vivos |
| **Interactive Server** | Mucha interactividad, pocos usuarios o lógica que no debe salir | Cada sesión ocupa memoria en el servidor mientras dure |
| **Interactive WebAssembly** | Trabajo sin conexión, tardes abiertas o cliente sin servidor propio | La primera descarga se nota en redes lentas |
| **Interactive Auto** | No sabes el destino del usuario o quieres lo mejor de los dos | Duplica esfuerzo: arranca en un sitio y termina en otro |

```mermaid
flowchart TD
    A{"¿Reacciona la<br/>pantalla al usuario?"} -->|"No"| B["Static SSR"]
    A -->|"Sí"| C{"¿Quién tiene que<br/>aguantar la carga?"}
    C -->|"Mi servidor, y los<br/>usuarios son pocos"| D["Interactive Server"]
    C -->|"El navegador, o hay<br/>que funcionar sin red"| E["Interactive WebAssembly"]
    C -->|"Las dos cosas según<br/>de dónde venga el usuario"| F["Interactive Auto"]

    style A fill:#607D8B,color:#fff
    style B fill:#607D8B,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#9C27B0,color:#fff
```

> 💡 **Para el examen:** las preguntas de siempre son dos. ¿Qué diferencia hay entre servidor y WebAssembly? En uno la lógica no sale del servidor y la sesión vive mientras el usuario está dentro; en el otro el programa baja una vez y después trabaja solo. ¿Y Auto? Que empieza en servidor mientras se descarga el cliente y sigue en WebAssembly.

> ⚠️ **Advertencia:** no pongas interactivo lo que no reacciona. Cada pantalla encendida en modo servidor mantiene una sesión abierta, y cada pantalla en modo cliente engorda la descarga: el modo no es un premio, es una factura.

📌 **Ejemplo real:** Amazon. La página de producto basta con pintarla (estático sirve), mientras que el carrito y el selector de variantes sí que necesitan responder a cada cambio: mismo sitio, decisiones distintas pantalla a pantalla.

## 2.6. Buenas prácticas

- **Empieza estático**: toda pantalla nace sin `@rendermode`; la interactividad se enciende cuando se demuestra que hace falta
- **El modo se decide donde se monta**: escribe componentes ajenos al modo y pon la etiqueta en la página que los usa
- **Cuida el doble arranque**: con prerender, el código de arranque corre dos veces; lo que no deba repetirse se protege
- **Un solo proyecto, varios modos**: no crees una app por cada arquitectura; la convivencia es el modelo unificado
- **Mira el HTML antes de dudar**: con **F12** compruebas si la página trae el script y si el modo esperado arrancó

## 2.7. Reto: monta tu cliente de Funkos en el modelo unificado

> Reparte los modos de tu cliente pantalla a pantalla, arráncalo con la plantilla de .NET 11 y comprueba en el navegador qué llega antes y qué se enciende después.

### 2.7.1. Contexto

**Paso 0:** en papel, lista las pantallas de tu cliente (portada, listado, ficha, alta y búsqueda) y marca con la tabla del apartado 2.5 cuál necesita responder al usuario y cuál basta con pintar. Después necesitas el SDK de .NET 11 y la guía del punto 00.

### 2.7.2. Decisiones de modo

| Pantalla | ¿Responde al usuario? | Modo elegido | Motivo |
|---|---|---|---|
| **Portada** | No | | |
| **Listado de figuras** | | | |
| **Ficha de figura** | | | |
| **Alta de figura** | Sí | | |
| **Buscador** | Sí | | |

Rellena la tabla antes de tocar el teclado: el motivo de la última columna es lo que se lleva al README.

### 2.7.3. Retos

1. **En papel primero:** termina la tabla de decisiones y comprueba que cada modo está justificado con una frase, no con un "porque sí"
2. Crea la solución y el proyecto con `dotnet new blazor`, poniendo en `-int` el modo que más pantallas hayas marcado; comprueba en el `.csproj` que el proyecto sale en `net11.0`
3. Deja la portada sin `@rendermode` y comprueba con **F12** que su HTML llega ya pintado y trae el script de Blazor al final del `<body>`
4. Crea la página `/funkos` con `@page "/funkos"` y la etiqueta `@rendermode` de tu decisión, con un botón que cambie un dato de la vista; comprueba con **F12** que al pulsarlo no se recarga el documento
5. Monta dentro de esa página un componente de listado y ponle en su uso un `@rendermode` distinto al de la página; comprueba que las dos pantallas conviven en la misma dirección
6. Comprueba que la página responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Vuelve a la página del paso 4 con `@rendermode new InteractiveServer(prerender: false)` y compara con **F12** el momento en que aparece el contenido
- Repite el paso 3 con un proyecto creado en otra carpeta con `-int None` y anota en el README qué cambia en la respuesta

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Razor de componentes** | El mismo lenguaje de plantillas, pero la pieza es la clase y vive más allá de una petición |
| **Modelo unificado** | Un solo tipo de proyecto en .NET 11, con cuatro modos de render |
| **`@rendermode`** | La etiqueta que decide el modo, en la página entera o en el uso de una pieza |
| **Prerender** | El servidor pinta antes de que el cliente se levante; después llega el script y la página se enciende |
| **Elección** | Pantalla estática si no reacciona; si reacciona, el modo lo decide quién aguanta la carga |
| **Comprobado** | Tabla de decisiones con motivo; portada estática con script en el HTML; página `/funkos` interactiva sin recarga y respondiendo **200** |

**¿Qué viene después?**

En el siguiente punto abrimos la anatomía de un componente: sus tres partes (plantilla, estado y comportamiento), el ciclo de vida que las mueve y la razón por la que se vuelve a pintar.
