- [15. Blazor híbrido en escritorio: alojar componentes con BlazorWebView](#15-blazor-híbrido-en-escritorio-alojar-componentes-con-blazorwebview)
  - [15.1. Qué es BlazorWebView](#151-qué-es-blazorwebview)
  - [15.2. El proyecto WPF y su arranque](#152-el-proyecto-wpf-y-su-arranque)
  - [15.3. Compartir la misma biblioteca con la web](#153-compartir-la-misma-biblioteca-con-la-web)
  - [15.4. Recursos estáticos en el huésped de escritorio](#154-recursos-estáticos-en-el-huésped-de-escritorio)
  - [15.5. Caso AulaChat: el tercer cliente](#155-caso-aulachat-el-tercer-cliente)
  - [15.6. Buenas prácticas](#156-buenas-prácticas)
  - [15.7. Reto: abre tu cliente de Funkos en una ventana de Windows](#157-reto-abre-tu-cliente-de-funkos-en-una-ventana-de-windows)
    - [15.7.1. Contexto](#1571-contexto)
    - [15.7.2. Mapa del huésped](#1572-mapa-del-huésped)
    - [15.7.3. Retos](#1573-retos)



# 15. Blazor híbrido en escritorio: alojar componentes con BlazorWebView

> 💡 **Punto de partida:** Abres una aplicación instalada en tu equipo y dentro hay una pantalla que se comporta como una web: se actualiza sola, tiene su scroll y hasta su barra de direcciones interna, pero vive en una ventana de Windows con su icono en el escritorio. Ese interior es un navegador del sistema embebido en la ventana. La pregunta de este punto es cómo consiguen tus componentes entrar ahí sin reescribirse, y la respuesta es un control llamado `BlazorWebView`.

En este punto aprenderás qué es el `BlazorWebView`, a crear el proyecto WPF que lo monta, a compartir con la web la misma biblioteca de componentes, a servir sus recursos estáticos desde el huésped y a ver el tercer cliente de AulaChat funcionando.

**Objetivos de aprendizaje:**

- Explicar qué es el `BlazorWebView` y qué papel juega WebView2 dentro
- Crear y arrancar un proyecto WPF con el SDK Razor y el control montado
- Compartir la misma biblioteca de componentes entre la web y el escritorio
- Servir los recursos estáticos de la biblioteca y del huésped con `_content` y `wwwroot`
- Reconocer las piezas de arranque de un huésped de escritorio real

> 📝 **Nota:** seguimos con ProductosApp y con la biblioteca del punto 14: este punto es el paso de la teoría al programa instalado, y el alcance es solo alojar componentes: sin ventanas a medida, ni bandeja del sistema, ni logging propio de escritorio.

## 15.1. Qué es BlazorWebView

El `BlazorWebView` es un control de escritorio (WPF o Windows Forms) cuyo interior no es un `<div>` cualquiera: es una superficie de WebView2, el motor de Edge que Windows trae de serie, ejecutando los componentes Razor de tu biblioteca con el marco de Blazor dentro de la propia ventana. Sin descarga de WebAssembly, sin dirección web, sin servidor detrás: el motor está en tu proceso.

```mermaid
graph TD
    A["La ventana de Windows<br/>WPF con su título y su icono"] --> B["BlazorWebView<br/>el control que aloja"]
    B --> C["WebView2<br/>el motor del sistema"]
    C --> D["Tu biblioteca de componentes<br/>MISMA que la de la web"]
    D --> E["Servicios de la DI<br/>registrados por el huésped"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#4CAF50,color:#fff
```

Tres piezas que conviene separar con claridad:

| Pieza | Qué es | Quién la aporta |
|---|---|---|
| **BlazorWebView** | El control que manda la biblioteca a la superficie | El paquete `Microsoft.AspNetCore.Components.WebView.Wpf` |
| **WebView2** | El navegador del sistema que dibuja | Windows, con su WebView2 instalado |
| **Tu biblioteca** | Los componentes, igual que en la web | Tu proyecto RCL del punto 14 |

📌 **Ejemplo real:** Teams. Su aplicación de escritorio es una ventana del sistema cuyo interior es HTML: cuando la abres, lo que ves dentro se pinta como una web. Tu caso es el mismo patrón, pero con C# y Razor como dueños de todo el interior.

> ⚠️ **Advertencia:** el control necesita que el motor de WebView2 esté instalado en la máquina; si falta, la aplicación se cae al arrancar con `WebView2RuntimeNotFoundException`. En los equipos de clase viene con Edge, pero si un equipo viejo no lo trae, es lo primero que se comprueba.

> 💡 **Consejo:** el `BlazorWebView` no trae F12: la ventana no es un navegador con herramientas. Para mirar dentro, el depurador de .NET con puntos de parada en tus componentes, que es además donde ya trabajas.

## 15.2. El proyecto WPF y su arranque

El proyecto de escritorio no es un proyecto WPF corriente: es un proyecto WPF que usa el SDK de Razor para que sus ficheros estáticos y su control funcionen. Estos son los pasos, en orden, con lo que marca cada uno:

```bash
# 1. La base del proyecto de escritorio
dotnet new wpf -n FunkosUi.Wpf

# 2. El paquete del control (tras cambiar el SDK en el .csproj)
dotnet add package Microsoft.AspNetCore.Components.WebView.Wpf

# 3. La referencia a la biblioteca compartida del punto 14
dotnet add reference ../FunkosUi/FunkosUi.csproj
```

Y estos son los tres cambios de fichero que conviene entender de cada uno:

```xml
<!-- FunkosUi.Wpf.csproj: el SDK manda en este proyecto -->
<Project Sdk="Microsoft.NET.Sdk.Razor">

    <PropertyGroup>
        <OutputType>WinExe</OutputType>
        <!-- Versión de Windows: el motor de composición de WebView2
             exige el ensamblado del SDK de Windows -->
        <TargetFramework>net10.0-windows10.0.19041.0</TargetFramework>
        <UseWPF>true</UseWPF>
    </PropertyGroup>
</Project>
```

```csharp
// App.xaml.cs: los servicios, ANTES de la ventana
var servicios = new ServiceCollection();

// Imprescindible: registra el control y su puente de JavaScript.
// Sin esta línea, el control falla al aplicar la plantilla.
servicios.AddWpfBlazorWebView();

// Tus servicios compartidos y los propios de esta casa
servicios.AddFunkosUi(config);

// La ventana necesita el proveedor ya construido: no uses StartupUri
App.Servicios = servicios.BuildServiceProvider();

var ventana = new MainWindow();
MainWindow = ventana;
ventana.Show();
```

```xml
<!-- MainWindow.xaml: el control dentro de la ventana -->
<Window x:Class="FunkosUi.Wpf.MainWindow"
        xmlns:blazor="clr-namespace:Microsoft.AspNetCore.Components.WebView.Wpf;assembly=Microsoft.AspNetCore.Components.WebView.Wpf"
        xmlns:ui="clr-namespace:FunkosUi;assembly=FunkosUi"
        Title="Funkos Ui" Width="1100" Height="720">

    <blazor:BlazorWebView HostPage="wwwroot/index.html">
        <blazor:BlazorWebView.RootComponents>
            <blazor:RootComponent Selector="#app"
                                  ComponentType="{x:Type ui:App}" />
        </blazor:BlazorWebView.RootComponents>
    </blazor:BlazorWebView>
</Window>
```

📌 **Ejemplo real:** AulaChat. Su ventana de escritorio monta exactamente este esqueleto: el control con su `HostPage`, su `RootComponent` apuntando al `App.razor` de la biblioteca y los servicios construidos antes de abrir la ventana.

> ⚠️ **Advertencia:** tres trampas de arranque, y las tres se ven al primer `dotnet run`: SDK plano en vez de `Microsoft.NET.Sdk.Razor` (la ventana sale en blanco: no hay manifiesto de ficheros estáticos), `TargetFramework` sin versión de Windows (crash al aplicar la plantilla) y olvido de `AddWpfBlazorWebView` (el control no encuentra sus servicios).

> 💡 **Consejo:** la ventana se crea después del proveedor de servicios y no con `StartupUri`: el `BlazorWebView` necesita que exista la DI cuando se monta. El orden del arranque es la mitad de los problemas de este huésped.

## 15.3. Compartir la misma biblioteca con la web

Aquí se cobra lo que prometió el punto 14: el mismo proyecto `ProjectReference` en las dos casas, y la misma pieza compilada dos veces en dos programas distintos.

| | El huésped web (puntos 8 y 12) | El huésped de escritorio |
|---|---|---|
| **Proyecto** | `blazor` o `blazorwasm` | WPF con SDK Razor |
| **Referencia a la biblioteca** | `ProjectReference` | `ProjectReference` |
| **Quién ejecuta los componentes** | El navegador (o el servidor, en modo servidor) | WebView2, en tu proceso |
| **Su configuración** | `wwwroot/appsettings.json` | `appsettings.json` al lado del `.exe` |
| **Su almacenamiento** | `localStorage` con JavaScript | Un fichero en el equipo |

El reparto es el del punto 14 con un caso más: lo que la biblioteca pide por interfaz, cada huésped lo implementa; y los ficheros de configuración no viajan: cada casa lee el suyo.

```mermaid
graph TD
    U["FunkosUi<br/>la biblioteca"] --> W["Se compila dentro de<br/>FunkosUi.Web"]
    U --> X["Se compila dentro de<br/>FunkosUi.Wpf"]
    W --> P["Una app web<br/>que se pide por dirección"]
    X --> Q["Un .exe<br/>que se instala"]
    P --> R["MISMA PANTALLA<br/>DOS PROGRAMAS"]
    Q --> R

    style U fill:#9C27B0,color:#fff
    style W fill:#2196F3,color:#fff
    style X fill:#FF9800,color:#fff
    style P fill:#2196F3,color:#fff
    style Q fill:#FF9800,color:#fff
    style R fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** AulaChat. La biblioteca `Client.Blazor.Components` compila dentro de su aplicación de navegador y dentro de su `.exe` de escritorio: mismas componentes, mismas stores, dos programas.

> 💡 **Consejo:** si algo de la biblioteca funciona en la web y falla en la ventana, sospecha en este orden: servicios que el huésped no registra, configuración que no encuentra y ficheros estáticos que no se sirven. Los tres son del huésped, no de la biblioteca.

## 15.4. Recursos estáticos en el huésped de escritorio

Cada casa sirve sus ficheros. En el escritorio, el `index.html` del `HostPage` es la carcasa de la ventana, y dentro conviven dos orígenes: el `wwwroot` propio del huésped y los `_content/...` de la biblioteca, que el SDK Razor publica igual que en la web.

```html
<!-- FunkosUi.Wpf/wwwroot/index.html: la carcasa de la ventana -->
<head>
    <base href="/" />
    <!-- Los estilos de la biblioteca, por su ruta _content -->
    <link href="_content/FunkosUi/css/app.css" rel="stylesheet" />
</head>
<body>
    <div id="app">Cargando...</div>
    <div id="blazor-error-ui">Algo ha fallado. <a href="">Recargar</a></div>
    <!-- Ojo al nombre: aquí NO hay motor de WebAssembly que descargar -->
    <script src="_framework/blazor.webview.js"></script>
</body>
```

Los tres detalles que se llevan a las respuestas de examen: el `<base href="/" />` del enrutamiento, la ruta `_content/NombreDeLaBiblioteca/...` para lo que vive en la biblioteca y el script **`blazor.webview.js`**, que es el de este huésped (el `blazor.webassembly.js` era del navegador; el `blazor.web.js`, del servidor).

| De dónde sale | Ejemplo | Quién lo sirve |
|---|---|---|
| `wwwroot` del huésped | `index.html`, iconos | El propio proyecto WPF |
| `_content/` de la biblioteca | `css/app.css`, `js/ui.js` | El pipeline de ficheros estáticos (SDK Razor) |
| `_framework/` | `blazor.webview.js` | El paquete del control |

```mermaid
graph TD
    A["La ventana: index.html<br/>el HostPage"] --> B["wwwroot del huésped<br/>iconos y su css"]
    A --> C["_content/FunkosUi/<br/>los estilos de la biblioteca"]
    A --> D["_framework/<br/>blazor.webview.js"]
    B --> E["Todo se sirve desde tu proceso<br/>SIN SERVIDOR NI RED"]
    C --> E
    D --> E

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Spotify. Su aplicación de escritorio es una ventana del sistema que, por dentro, sirve sus propios ficheros y los de su interfaz web: el programa no baja nada de la red, todo sale de la carpeta instalada.

> 📝 **Nota:** el JavaScript funciona dentro de la ventana: hay DOM de verdad, así que tu interop del punto 11 se comporta como en el navegador, con la única diferencia de que no hay barra de direcciones ni red detrás. Lo que no hay es consola: lo que un `console.log` diría en la web, aquí se dice con una salida de depuración.

> ⚠️ **Advertencia:** si la ventana sale en blanco, la lista de comprobación es: ¿el SDK es Razor?, ¿existe el `index.html` con su `<base>`?, ¿aparece `_content/` en la ruta de tu CSS? y ¿el `RootComponent` apunta al `App.razor` de la biblioteca con su selector `#app`?

## 15.5. Caso AulaChat: el tercer cliente

El cliente de escritorio de clase es el caso completo: la misma biblioteca, en una ventana, con su arranque resuelto. Este es su recorrido real de arranque:

```mermaid
sequenceDiagram
    participant S as Windows
    participant A as App.xaml.cs
    participant V as MainWindow
    participant B as BlazorWebView

    S->>A: Doble clic en el .exe
    A->>A: Configuración desde el disco<br/>(appsettings junto al .exe)
    A->>A: AddWpfBlazorWebView + servicios del huésped
    A->>A: BuildServiceProvider (el proveedor, primero)
    A->>V: new MainWindow y Show
    V->>B: El control arranca con su HostPage
    B->>B: Pinta App.razor de la biblioteca<br/>y la ventana cobra vida
```

| Pieza de AulaChat de escritorio | Qué hace | Punto de la unidad |
|---|---|---|
| SDK `Microsoft.NET.Sdk.Razor` | Activa los ficheros estáticos: sin él, ventana en blanco | 15.2 |
| `AddWpfBlazorWebView()` | Registra el control y su puente de JavaScript | 15.2 |
| `appsettings.json` junto al `.exe` | La configuración desde el disco, no desde el servidor | 14.3 |
| `ILocalStorageService` → `FileStorageService` | La sesión, en un fichero en lugar del navegador | 12.6 y 14.3 |
| `HttpClient` con su URL resuelta | Habla con el servidor como cualquier cliente | 8.3 |
| `HostPage` + `_content/...` | La carcasa y los estilos de la biblioteca | 15.4 |

📌 **Ejemplo real:** AulaChat. Su tercer cliente no tiene ni una línea de interfaz propia: arranca la configuración del disco, registra los servicios de su casa, construye el proveedor y abre la ventana que pinta la biblioteca de siempre.

> 💡 **Consejo:** si entiendes esta tabla, entiendes el bloque entero: el escritorio no aporta interfaz, aporta arranque, configuración e implementaciones.

## 15.6. Buenas prácticas

- **SDK Razor en el huésped**: sin él, no hay ficheros estáticos y la ventana sale en blanco
- **TFM con versión de Windows**: `net10.0-windows10.0.19041.0` y no un `net10.0-windows` plano
- **El proveedor, antes que la ventana**: sin `StartupUri`; los servicios primero
- **`AddWpfBlazorWebView()` siempre**: el control no se monta sin su registro
- **Cada casa lee su configuración**: en el escritorio, al lado del `.exe`
- **`blazor.webview.js`, no otro**: el script del huésped es este; no descarga WebAssembly

## 15.7. Reto: abre tu cliente de Funkos en una ventana de Windows

> Monta el huésped de escritorio de tu biblioteca: la misma interfaz de siempre, dentro de un programa instalado, con su configuración y sus servicios de casa.

### 15.7.1. Contexto

**Paso 0:** en papel, dibuja tu ventana: qué pinta el `BlazorWebView`, de dónde sale el `index.html` y qué servicios registra este huésped antes de abrir la ventana. La biblioteca es la del punto 14.

### 15.7.2. Mapa del huésped

| Pieza | Vive en el huésped WPF | Vive en la biblioteca |
|---|---|---|
| `MainWindow.xaml` con su `BlazorWebView` | Sí | |
| `wwwroot/index.html` (carcasa) | Sí | |
| `appsettings.json` del programa | Sí | |
| Registro de servicios (`AddWpfBlazorWebView`) | Sí | |
| Implementación de almacenamiento en fichero | Sí | La interfaz, sí |
| Componentes, stores y modelos | | Sí |
| `css` y `js` de los componentes | | Sí, servidos por `_content` |

### 15.7.3. Retos

1. **En papel primero:** termina el mapa del huésped y pégalo en el README
2. Crea el proyecto con `dotnet new wpf`, cámbiale el SDK a `Microsoft.NET.Sdk.Razor` y fija el `TargetFramework` con versión de Windows; añade el paquete `Microsoft.AspNetCore.Components.WebView.Wpf` y la referencia a tu biblioteca
3. Escribe el `wwwroot/index.html` del huésped con su `<base>`, el CSS por `_content/FunkosUi/...` y el script `blazor.webview.js`; comprueba que `HostPage` apunta a ese fichero
4. Monta el `BlazorWebView` con su `RootComponent` hacia el `App.razor` de la biblioteca y registra `AddWpfBlazorWebView()` antes de construir el proveedor; comprueba que **la ventana abre con la lista de figuras pintada** (lista de humo nº 1)
5. Cambia un valor de tu `appsettings.json` del huésped y comprueba que la ventana lo recoge al arrancar de nuevo (lista de humo nº 2): la configuración es del disco
6. Implementa el almacenamiento de la sesión en fichero y comprueba que, tras cerrar y abrir el programa, la preferencia sigue ahí mientras en la web vive en `localStorage` (lista de humo nº 3)
7. Comprueba con la lista de humo completa: la ventana arranca, pinta, navega entre pantallas y cierra sin errores en la salida de depuración

**Puntos extra:**

- Si la ventana queda en blanco, diagnostica con la lista del apartado 15.4 y anota en el README cuál de las cuatro comprobaciones fallaba
- Comprueba que tu interop del punto 11 (copiar enlace, por ejemplo) funciona dentro de la ventana: hay DOM de verdad

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **BlazorWebView** | El control que pinta componentes Razor dentro de una ventana, sobre WebView2 |
| **Proyecto WPF** | SDK Razor, TFM con versión de Windows, paquete del control y referencia a la biblioteca |
| **Arranque** | Configuración del disco, `AddWpfBlazorWebView`, proveedor construido y después la ventana |
| **Compartir** | La misma biblioteca en las dos casas; cada huésped, sus servicios y su configuración |
| **Recursos** | `wwwroot` propio + `_content/...` de la biblioteca + `blazor.webview.js` |
| **Comprobado** | Ventana con la lista pintada; configuración del disco recogida; sesión en fichero persistente; interop vivo dentro de la ventana; salida sin errores |

**¿Qué viene después?**

En el siguiente punto la ventana se identifica: quién es el usuario dentro de tus componentes, cómo se le muestra contenido distinto y cómo se protegen las pantallas, con Identity detrás.
