- [8. Blazor WebAssembly: ejecución en el cliente y consumo de APIs](#8-blazor-webassembly-ejecución-en-el-cliente-y-consumo-de-apis)
  - [8.1. Arranque en el navegador](#81-arranque-en-el-navegador)
  - [8.2. Prerender: pintar antes de que llegue el cliente](#82-prerender-pintar-antes-de-que-llegue-el-cliente)
  - [8.3. Consumo de APIs desde el componente](#83-consumo-de-apis-desde-el-componente)
  - [8.4. Tamaño de la descarga, caché y actualización](#84-tamaño-de-la-descarga-caché-y-actualización)
  - [8.5. Aplicación progresiva y modo sin conexión](#85-aplicación-progresiva-y-modo-sin-conexión)
  - [8.6. Caso AulaChat: el cliente web](#86-caso-aulachat-el-cliente-web)
  - [8.7. Buenas prácticas](#87-buenas-prácticas)
  - [8.8. Reto: baja tu cliente de Funkos al navegador](#88-reto-baja-tu-cliente-de-funkos-al-navegador)
    - [8.8.1. Contexto](#881-contexto)
    - [8.8.2. Mapa del arranque](#882-mapa-del-arranque)
    - [8.8.3. Retos](#883-retos)



# 8. Blazor WebAssembly: ejecución en el cliente y consumo de APIs

> 💡 **Punto de partida:** La primera vez que abres Google Maps en un portátil lento, tarda en arrancar; a partir de ahí, mover el mapa va fino y hasta parece que no va a ninguna parte. Ese "la primera vez" es el peaje de este modo: el navegador baja el programa entero, y cuando ya está, trabaja sin pedirle nada a nadie. ¿Y qué pasa exactamente mientras baja? En este punto sigues el arranque del cliente, su caché, su modo sin conexión y su conversación con las APIs.

En este punto aprenderás a seguir el arranque de un cliente WebAssembly desde el HTML hasta la primera pantalla, a aprovechar el prerender mientras se descarga, a hablar con tus APIs tratando el error de red como parte de la interfaz, y a medir, cachear y actualizar la descarga, hasta el punto de poder instalar la aplicación y abrirla sin red.

**Objetivos de aprendizaje:**

- Describir las cuatro fases del arranque de un cliente WebAssembly
- Explicar qué pinta el servidor en prerender mientras el cliente se descarga
- Consumir una API desde un componente con sus estados de carga y de error
- Explicar qué pesa, cómo se cachea y por qué una versión nueva se descarga
- Montar una PWA instalable y probar su modo sin conexión

> 📝 **Nota:** seguimos con ProductosApp y con la elección de casas del punto 1: aquí la lógica baja al navegador y el repositorio, si la aplicación es 100% cliente, vive dentro del propio cliente.

## 8.1. Arranque en el navegador

El cliente no arranca como una aplicación de servidor: arranca con un HTML mínimo que pinta el navegador, un script que enciende el marco y una descarga con tu programa dentro. Este es el HTML real de la plantilla, recortado:

```html
<!-- wwwroot/index.html, la carcasa que recibe el navegador -->
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8" />
    <base href="/" />
    <link rel="preload" id="webassembly" />
    <link rel="stylesheet" href="css/app.css" />
</head>
<body>
    <div id="app">
        <svg class="loading-progress">
            <circle r="40%" cx="50%" cy="50%" />
            <circle r="40%" cx="50%" cy="50%" />
        </svg>
    </div>

    <div id="blazor-error-ui">
        Algo ha fallado. <a href="." class="reload">Recargar</a>
    </div>
    <script src="_framework/blazor.webassembly#[.{fingerprint}].js"></script>
</body>
</html>
```

Y este es el `Program.cs` de la plantilla, que no se ejecuta en tu servidor: **se ejecuta en el navegador**, dentro de WebAssembly.

```csharp
// Program.cs de la plantilla blazorwasm: corre en el navegador
var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");
builder.RootComponents.Add<HeadOutlet>("head::after");

builder.Services.AddScoped(sp => new HttpClient
{
    BaseAddress = new Uri(builder.HostEnvironment.BaseAddress)
});

await builder.Build().RunAsync();
```

El orden completo es este:

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor estático

    N->>S: Pide index.html
    S-->>N: HTML con el splash de carga
    N->>S: Baja el marco de Blazor (el motor)
    N->>S: Baja las DLL de tu aplicación
    Note over N: WebAssembly arranca .NET aquí dentro
    N->>N: Ejecuta Program.cs en el navegador
    N->>N: App pinta la primera pantalla en #app
    Note over N: A partir de aquí, sin red<br/>para lo que es solo interfaz
```

Si el nombre WebAssembly aún te suena raro, su definición está en el apartado 1.2; lo que importa aquí es el orden en que bajan los ficheros, porque son los que se ven en la pestaña **Network** de la primera carga:

| Fichero | Qué es | Cuándo baja |
|---|---|---|
| `index.html` | La carcasa: el hueco de la interfaz, el aviso de error y el script de arranque | Siempre, en cada petición |
| `blazor.webassembly.[huella].js` | El arrancador: pide el motor y tus ensamblados y enciende .NET | La primera visita |
| `dotnet.native.[huella].wasm` | El motor de .NET, ya compilado a WebAssembly | La primera visita; después, la caché |
| `TuProyecto.[huella].wasm` | Tus ensamblados: desde .NET 10 bajan con extensión `.wasm`, no `.dll` | La primera visita; después, la caché |

📌 **Ejemplo real:** Google Maps. La primera visita cuesta un rato de carga; después, mover el mapa y cambiar de vista responde local, sin esperas. El mismo contrato tiene este modo: se paga al principio y se cobra después.

> ⚠️ **Advertencia:** todo lo que compilas en modo cliente baja al navegador: con F12 se puede ver el código intermedio de tu aplicación. No es un problema de seguridad en sí mismo, pero la lógica que no debe conocer nadie (precios de coste, reglas secretas, permisos) se queda en el servidor, hablando con tu API.

> 💡 **Consejo:** el splash de carga y el aviso de error ya vienen de serie en `index.html`: si una pantalla queda en blanco, mira `#blazor-error-ui` antes de depurar tu código.

## 8.2. Prerender: pintar antes de que llegue el cliente

Mientras el navegador se descarga el programa, el servidor no se queda mirando: si la página tiene prerender activado, el servidor la pinta ya, con tus componentes y tus datos. El usuario ve contenido en el primer envío y, cuando el cliente termina de bajar, la misma pantalla se "enciende" y pasa a ser interactiva.

| | Con prerender | Sin prerender |
|---|---|---|
| **Primer envío** | HTML con contenido real | HTML con el splash de carga |
| **Mientras baja el cliente** | El contenido ya se lee | Pantalla de espera |
| **Tu código de arranque** | Se ejecuta en el servidor y luego en el cliente | Solo en el cliente |
| **Cuándo responde al ratón** | Cuando el cliente termina de arrancar | Lo mismo |

📌 **Ejemplo real:** Un periódico online. El artículo se lee desde el primer segundo; los comentarios y los botones se activan cuando la aplicación termina de cargar. Los dos tiempos, en la misma pantalla.

> 📝 **Nota:** lo viste en el punto 2: el prerender ejecuta tu arranque dos veces. El matiz propio de este modo es que la segunda ejecución ocurre cuando el programa ya vive en el navegador, y que para llevar datos de una vuelta a la otra existe `[PersistentState]`.

> ⚠️ **Advertencia:** desactivar el prerender no es gratis: la pantalla tarda en mostrar nada hasta que el cliente arranca. Se apaga cuando el arranque del servidor es caro o cuando el doble disparo molesta, no por defecto.

## 8.3. Consumo de APIs desde el componente

La interfaz que corre en el navegador habla con el mundo por HTTP: el `HttpClient` que la plantilla registra en `Program.cs` ya trae la dirección base de tu aplicación. Y aquí vuelve lo de la unidad anterior: las APIs REST que montaste sirven de puente entre este cliente y tus datos.

```razor
@* Components/ListadoProductos.razor *@
@inject HttpClient Http

@if (error is not null)
{
    <p class="aviso">@error</p>
}
else if (productos is null)
{
    <p><em>Cargando el catálogo...</em></p>
}
else
{
    <ul>
        @foreach (var p in productos)
        {
            <li>@p.Nombre</li>
        }
    </ul>
}

@code {
    private List<Producto>? productos;
    private string? error;

    protected override async Task OnInitializedAsync()
    {
        try
        {
            productos = await Http.GetFromJsonAsync<List<Producto>>("api/productos");
        }
        catch (HttpRequestException)
        {
            error = "No se ha podido hablar con el servidor.";
        }
    }
}
```

Lo que enseña este ejemplo es la regla de oro de toda pantalla que habla con la red: la pantalla necesita tres estados, no uno.

| Estado | Qué pinta | Cuándo |
|---|---|---|
| **Cargando** | Un "esperando" con dignidad | Mientras promete la petición |
| **Con dato** | La lista de verdad | Cuando la respuesta llega |
| **Con error** | Un mensaje entendible y un reintento | Cuando la red o el servidor fallan |

¿Y si el servidor no contesta? El navegador lanza `HttpRequestException` y, si no la coges, la pantalla se queda muda. Cogerla y traducirla al usuario es parte del diseño, no un extra.

📌 **Ejemplo real:** AulaChat. Su cliente pide las estadísticas al servidor con un `HttpClient` de tres segundos de espera; si no llegan a tiempo, la pantalla sigue funcionando sin ellas en lugar de quedarse colgada esperando.

> ⚠️ **Advertencia:** si tu API vive en otro origen (otro dominio o puerto), el navegador exige CORS en el servidor, que ya viste en la unidad anterior; sin esa cabecera, la petición falla aunque tu API esté perfecta.

> 💡 **Consejo:** el `GetFromJsonAsync` viene de `System.Net.Http.Json`, que la plantilla ya importa; si el editor te subraya el método, falta el `@using` en `_Imports.razor`.

## 8.4. Tamaño de la descarga, caché y actualización

La factura de este modo se paga en megas: el marco de .NET y tus librerías bajan en la primera visita. Después manda la caché, y aquí es donde entra la estrategia de versiones de .NET 11.

```mermaid
graph LR
    A["Primera visita<br/>HTML + marco + DLL<br/>TODO NUEVO"] --> B["El navegador<br/>guarda en caché"]
    B --> C["Segunda visita<br/>HTML + los ficheros<br/>QUE HAYAN CAMBIADO"]
    C --> D["Arranque desde caché<br/>MUCHO MÁS RÁPIDO"]

    style A fill:#f44336,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#4CAF50,color:#fff
```

Lo que hace .NET 11 para que esto funcione bien:

- **Direcciones con huella**: los ficheros del marco se publican con un código en la dirección (lo has visto en el `index.html`: `blazor.webassembly#[.{fingerprint}].js`); si la versión cambia, cambia la dirección y el navegador baja lo nuevo; si no cambia, se queda con la caché
- **Un pedido menos**: la información de arranque (`blazor.boot.json`) va dentro del propio `dotnet.js`, así que no hace falta una petición aparte
- **Compresión en el servidor**: los ficheros se publican ya comprimidos
- **Menos peso**: poda de código y, si lo pides, compilación AOT para que baje binario nativo en lugar de código intermedio
- **Variables de entorno por la vía normal**: desde .NET 11 el `WebAssemblyHostBuilder` carga las variables de entorno en `IConfiguration`, así que se leen con la configuración de siempre en vez de montar un puente propio

| Quiero... | Palanca |
|---|---|
| Que pese menos la primera carga | Poda de código, AOT, y mirar qué librerías cargas |
| Que la segunda visita sea instantánea | Caché del navegador + direcciones con huella |
| Que los usuarios reciban la versión nueva | Publicar: la huella nueva fuerza la descarga |
| Ver qué ha bajado realmente | **F12** → **Network**, filtrando por `.dll` y `.wasm` |

📌 **Ejemplo real:** Google Maps. La primera vez que visitas una zona tarda en pintar y la siguiente sale al instante, porque el navegador guardó los azulejos; cuando Maps cambia, sus ficheros llegan con dirección nueva y el navegador baja la versión actualizada sin preguntarte nada.

> 🔧 **Truco:** en la pestaña **Network**, recargando dos veces seguidas verás la diferencia: la primera, todo color rojo de descarga; la segunda, casi todo en **disk cache**. Si no es así, alguien está sirviendo esos ficheros sin caché.

> ⚠️ **Advertencia:** cada actualización que toca los ficheros del marco obliga a bajarlos otra vez a tus usuarios. Por eso se versiona con criterio: no publiques por un cambio de una coma.

## 8.5. Aplicación progresiva y modo sin conexión

Una PWA (aplicación web progresiva) es una web que el navegador puede instalar como si fuera una aplicación y que, con un trabajador de servicio, aprende a arrancar sin red. La plantilla la trae con `-p` y la monta entera.

```bash
# El cliente instalable y con modo sin conexión
dotnet new blazorwasm -n TiendaClientWasm -p
```

La instalación se anuncia con un manifiesto: nombre, icono y cómo debe verse la ventana cuando alguien la instale.

```json
// wwwroot/manifest.webmanifest, extracto
{
  "name": "TiendaClientWasm",
  "short_name": "Tienda",
  "start_url": "./",
  "display": "standalone",
  "icons": [
    { "src": "icon-192.png", "sizes": "192x192" },
    { "src": "icon-512.png", "sizes": "512x512" }
  ]
}
```

Y la memoria sin conexión la lleva el trabajador de servicio, que la plantilla registra en el propio `index.html`: `navigator.serviceWorker.register('service-worker.js', { updateViaCache: 'none' })`.

```mermaid
graph TD
    A["Primera visita<br/>con red"] --> B["El trabajador de servicio<br/>guarda la aplicación"]
    B --> C["El navegador la instala<br/>icono propio y ventana aparte"]
    C --> D{"¿Hay red?"}
    D -->|"Sí"| E["Arranca normal<br/>y actualiza la caché"]
    D -->|"No"| F["Arranca desde la caché<br/>APLICACIÓN SIN CONEXIÓN"]
    E --> B
    F --> G["Tu API responde:<br/>ESTO SÍ NECESITA RED"]

    style A fill:#607D8B,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#4CAF50,color:#fff
    style G fill:#f44336,color:#fff
```

| Sin conexión sigue funcionando | Sin conexión no funciona |
|---|---|
| La interfaz y las pantallas ya cargadas | Las llamadas a tu API |
| El estado que vive en el cliente | Cualquier dato nuevo del servidor |
| El buscador sobre los datos cargados | El inicio de sesión nuevo |

> 📝 **Nota:** hay un detalle de fábrica que conviene saber: en desarrollo, el trabajador de servicio de la plantilla no cachea nada, a propósito, para que los cambios se vean al instante. El modo sin conexión se prueba sobre la aplicación publicada, no sobre `dotnet watch`.

> ⚠️ **Advertencia:** lo que la PWA cachea son tus ficheros, no tus datos. Si la API es parte imprescindible de la pantalla, la app abre sin red y se queda esperando: decide qué tiene caché propio y qué avisa de que le falta conexión.

📌 **Ejemplo real:** Pinterest. Se puede instalar desde el navegador con su icono y su ventana propia, y una vez dentro, la navegación por lo ya cargado no pide permiso a la red: es el mismo patrón que estás montando.

## 8.6. Caso AulaChat: el cliente web

El cliente web de clase es un cliente WebAssembly de verdad, con sus decisiones tomadas: qué se pinta al arrancar, dónde se guarda la sesión y cómo se habla con el servidor.

| Pieza de AulaChat | Qué hace | Punto de la unidad |
|---|---|---|
| `wwwroot/index.html` | Splash, `#blazor-error-ui` y el registro del trabajador | 8.1 |
| `Program.cs` | Configuración, Serilog de navegador y registro de las stores | 8.1 |
| `wwwroot/appsettings.json` | La URL del servidor y las opciones del cliente | 8.3 |
| `HttpClient` con tres segundos | Las peticiones a la API con su tiempo de espera | 8.3 |
| `SesionStore` con `localStorage` | La sesión recordada, guardada por JSInterop | 12.6 |
| `dotnet watch --project` | El desarrollo con recarga del cliente | 00 |

📌 **Ejemplo real:** El arranque de AulaChat es el de cualquier cliente de esta unidad: el navegador baja el programa, `Program.cs` se ejecuta en él, la pantalla pinta, y solo cuando hace falta (conectar, pedir historial) se habla con el servidor.

> 💡 **Consejo:** cuando dudes de por qué una cosa funciona sin red y otra no, mira de dónde sale el dato: si sale de tu `HttpClient`, necesita red; si sale del estado del cliente, no.

## 8.7. Buenas prácticas

- **Tres estados para toda pantalla que hable con la red**: cargando, con dato y con error, los tres diseñados
- **La lógica sensible se queda en el servidor**: lo que baja al navegador, se puede leer con F12
- **Publica pensando en la caché**: direcciones con huella, versiones con criterio y una sola actualización de verdad
- **Prueba sin conexión sobre la publicación**: en desarrollo el trabajador de servicio no cachea nada
- **Separa interfaz sin red de datos con red**: la PWA abre; tu API decide qué puede responder
- **Mide antes de optimizar**: **Network** te dice qué pesa y qué no hace falta bajar

## 8.8. Reto: baja tu cliente de Funkos al navegador

> Monta tu cliente como aplicación WebAssembly que arranca, cachea y se instala, y comprueba cada fase del arranque con las herramientas del navegador.

### 8.8.1. Contexto

**Paso 0:** en papel, dibuja el arranque de tu cliente (HTML, descarga, primera pantalla) y marca qué pantallas hablan con datos remotos y cuáles viven de su repositorio en memoria, que es el modo 100% cliente que elegimos en el punto 1.

### 8.8.2. Mapa del arranque

| Fase | Qué ocurre | Cómo lo compruebas |
|---|---|---|
| **1. HTML** | El navegador pinta la carcasa con su splash | **F12** → **Network**, primera petición |
| **2. Descarga** | Bajan el marco y tus DLL | Filtro `.dll` y `.wasm` en **Network** |
| **3. Arranque** | `Program.cs` corre en el navegador | Punto de parada en el depurador |
| **4. Pantalla** | Tu componente pinta en `#app` | Que la primera vista muestre datos |
| **5. Caché** | La segunda visita baja mucho menos | Recargar y comparar **Network** |
| **6. Sin conexión** | La app publicada abre sin red | Publicación en modo avión |

### 8.8.3. Retos

1. **En papel primero:** termina el mapa de arranque y pégalo en el README del proyecto
2. Crea el cliente con `dotnet new blazorwasm`, con su repositorio en memoria para las figuras; comprueba que la portada pinta sin que exista servidor detrás
3. Abre **F12** → **Network** y comprueba las fases 1 y 2: el HTML y después la descarga del marco y las DLL; anota en el README cuánto pesa la primera carga
4. Pon un punto de parada en el `Program.cs` del cliente y ejecuta: comprueba que salta en el navegador, no en el servidor (y que con **F12** → **Sources** puedes ver tu código ahí)
5. Prepara una pantalla con los tres estados (cargando, dato, error) apuntando a una URL de API que no existe: comprueba que se ve el mensaje de error entendible y no una pantalla muda
6. Publica con `dotnet publish -c Release` y comprueba que la carpeta de salida es estática: HTML, JS y DLL, sin instalación de .NET en ningún servidor
7. Vuelve a publicar con `-pwa` (o crea una copia con esa opción) y comprueba en **F12** → **Application** que el manifiesto está enlazado y el trabajador de servicio registrado
8. Comprueba la fase 6: con la aplicación publicada abierta una vez, activa el modo avión, recarga y mira si arranca; anota en el README qué se veía y qué no

**Puntos extra:**

- Cambia el nombre de la aplicación en `manifest.webmanifest`, vuelve a publicar e instala la PWA en tu equipo con su icono propio
- Mide con **Network** cuánto baja tu aplicación y qué librerías pesan más; anótalo en el README como punto de partida para el punto 18

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Arranque** | HTML con splash, descarga del marco y tus DLL, y `Program.cs` ejecutándose en el navegador |
| **Prerender** | El servidor pinta mientras el cliente baja; tu arranque corre en los dos lados |
| **API desde el componente** | `HttpClient` con dirección base y tres estados: cargando, dato y error |
| **Descarga y caché** | Ficheros con huella: lo que cambia baja de nuevo, lo que no, se queda en caché |
| **PWA** | Manifiesto para instalar y trabajador de servicio para arrancar sin red; los datos, no |
| **Comprobado** | Fases del arranque vistas en **Network**; punto de parada saltando en el navegador; estado de error visible con la API inexistente; publicación estática; PWA con manifiesto y sin conexión probada; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto vuelve a haber convivencia: cómo meter componentes dentro de las páginas Razor y de las vistas de controladores que ya tienes, para migrar por partes sin reescribirlo todo.
