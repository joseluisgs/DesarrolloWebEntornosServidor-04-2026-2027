- [20. Resumen y conclusiones](#20-resumen-y-conclusiones)
  - [20.1. Mapa conceptual de la unidad](#201-mapa-conceptual-de-la-unidad)
  - [20.2. Conceptos clave](#202-conceptos-clave)
    - [Parte 1: modelos de componentes](#parte-1-modelos-de-componentes)
      - [Punto 00: plantillas y comandos de Blazor](#punto-00-plantillas-y-comandos-de-blazor)
      - [Punto 01: arquitectura de componentes](#punto-01-arquitectura-de-componentes)
      - [Punto 02: el modelo unificado](#punto-02-el-modelo-unificado)
      - [Punto 03: anatomía de un componente](#punto-03-anatomía-de-un-componente)
      - [Punto 04: componentes reutilizables](#punto-04-componentes-reutilizables)
      - [Punto 05: enlazado de datos y eventos](#punto-05-enlazado-de-datos-y-eventos)
    - [Parte 2: navegación y ejecución](#parte-2-navegación-y-ejecución)
      - [Punto 06: enrutamiento, maquetas y navegación](#punto-06-enrutamiento-maquetas-y-navegación)
      - [Punto 07: servidor, circuitos y SignalR](#punto-07-servidor-circuitos-y-signalr)
      - [Punto 08: WebAssembly y consumo de APIs](#punto-08-webassembly-y-consumo-de-apis)
      - [Punto 09: convivencia con páginas y controladores](#punto-09-convivencia-con-páginas-y-controladores)
    - [Parte 3: interfaz viva](#parte-3-interfaz-viva)
      - [Punto 10: formularios y validación](#punto-10-formularios-y-validación)
      - [Punto 11: interoperabilidad con JavaScript](#punto-11-interoperabilidad-con-javascript)
      - [Punto 12: comunicación multinivel y store](#punto-12-comunicación-multinivel-y-store)
    - [Parte 4: terceros, híbrido y seguridad](#parte-4-terceros-híbrido-y-seguridad)
      - [Punto 13: servicios de terceros](#punto-13-servicios-de-terceros)
      - [Punto 14: aplicaciones híbridas y huéspedes](#punto-14-aplicaciones-híbridas-y-huéspedes)
      - [Punto 15: BlazorWebView en escritorio](#punto-15-blazorwebview-en-escritorio)
      - [Punto 16: autenticación en componentes](#punto-16-autenticación-en-componentes)
    - [Parte 5: calidad y entrega](#parte-5-calidad-y-entrega)
      - [Punto 17: pruebas y depuración](#punto-17-pruebas-y-depuración)
      - [Punto 18: optimización del rendimiento](#punto-18-optimización-del-rendimiento)
      - [Punto 19: documentación y despliegue](#punto-19-documentación-y-despliegue)
  - [20.3. Herramientas y perfiles](#203-herramientas-y-perfiles)
    - [SDK y CLI](#sdk-y-cli)
    - [NuGet (paquetes habituales)](#nuget-paquetes-habituales)
    - [IDE](#ide)
  - [20.4. Errores comunes a evitar](#204-errores-comunes-a-evitar)
  - [20.5. Checklist de supervivencia](#205-checklist-de-supervivencia)
    - [Parte 1: modelos de componentes](#parte-1-modelos-de-componentes-1)
    - [Parte 2: navegación y ejecución](#parte-2-navegación-y-ejecución-1)
    - [Parte 3: interfaz viva](#parte-3-interfaz-viva-1)
    - [Parte 4: terceros, híbrido y seguridad](#parte-4-terceros-híbrido-y-seguridad-1)
    - [Parte 5: calidad y entrega](#parte-5-calidad-y-entrega-1)
  - [20.6. Glosario de términos](#206-glosario-de-términos)
  - [20.7. Ejercicios de repaso](#207-ejercicios-de-repaso)
  - [20.8. ¿Qué viene después?](#208-qué-viene-después)
  - [20.9. Mapa de conexiones entre temas](#209-mapa-de-conexiones-entre-temas)



# 20. Resumen y conclusiones

> 💡 **Punto de partida:** Has recorrido la unidad entera, desde la primera pieza de interfaz hasta la ventana instalada en el escritorio. Este resumen consolida todo en una sola mirada.

Aquí repasas en una página los veinte puntos de la unidad: qué es cada cosa, con qué herramienta se hace y dónde se equivoca la gente. Úsalo como referencia rápida antes del examen y como índice para volver al punto que te falte.

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales de la unidad
- Consolidar el vocabulario técnico
- Tener una referencia rápida para el examen

## 20.1. Mapa conceptual de la unidad

```mermaid
graph TD
    UD04["UD04: Aplicaciones Web Híbridas y Componentes de Servidor en .NET"] --> P1["Parte 1:<br/>Modelos de componentes"]
    UD04 --> P2["Parte 2:<br/>Navegación y ejecución"]
    UD04 --> P3["Parte 3:<br/>Interfaz viva"]
    UD04 --> P4["Parte 4:<br/>Terceros, híbrido y seguridad"]
    UD04 --> P5["Parte 5:<br/>Calidad y entrega"]
    UD04 --> M["Los cuatro modos de render"]
    M --> M1["Static SSR<br/>el servidor pinta"]
    M --> M2["Interactive Server<br/>la lógica en el circuito"]
    M --> M3["Interactive WebAssembly<br/>la lógica baja"]
    M --> M4["Interactive Auto<br/>lo mejor de los dos"]

    style UD04 fill:#2196F3,color:#fff
    style P1 fill:#607D8B,color:#fff
    style P2 fill:#607D8B,color:#fff
    style P3 fill:#607D8B,color:#fff
    style P4 fill:#607D8B,color:#fff
    style P5 fill:#607D8B,color:#fff
    style M fill:#9C27B0,color:#fff
    style M1 fill:#FF9800,color:#fff
    style M2 fill:#2196F3,color:#fff
    style M3 fill:#FF9800,color:#fff
    style M4 fill:#4CAF50,color:#fff
```

## 20.2. Conceptos clave

### Parte 1: modelos de componentes

#### Punto 00: plantillas y comandos de Blazor

- Plantillas `blazor` y `blazorwasm` con sus opciones (`-int`, `-p`, `-au`), `razorclasslib`, `wpf` y `nunit`
- Órdenes diarias: `build`, `run --project`, `watch`, `publish`, `test` y `format`
- El cliente trae sus paquetes con LibMan o npm; las herramientas, con `dotnet tool`

📌 **Ejemplo real:** La propia guía, que es lo que abres el día del examen.

#### Punto 01: arquitectura de componentes

- Un componente es plantilla, estado y comportamiento; la página de siempre, solo pinta
- Tres casas donde corre la lógica: servidor, cliente e híbrido
- Redirección de ejecución: el servidor devuelve HTML o devuelve un proceso
- Ciclo de una petición: recibido, renderizado, enviado y vuelta a pintar

📌 **Ejemplo real:** Amazon y su carrusel: servidor para la página, componente vivo para lo que se mueve.

#### Punto 02: el modelo unificado

- Un solo tipo de proyecto con cuatro modos de render; la etiqueta `@rendermode` decide página a página
- Prerender: el servidor pinta mientras el cliente se levanta; `blazor.web.js` arranca la fiesta
- En .NET 10 el script va con huella y la plantilla trae `NotFound.razor` y su `ReconnectModal`

📌 **Ejemplo real:** YouTube, con pantallas que bastan con leer y otras que responden solas.

#### Punto 03: anatomía de un componente

- Plantilla con `@if` y `@foreach`, estado que obliga a repintar y comportamiento con sus manejadores
- Ciclo de vida: `OnInitialized`, `OnParametersSet`, `OnAfterRender` y `Dispose`
- Repintado por comparación de árboles; `StateHasChanged` solo llegando de fuera
- Declaración: `[Parameter]`, directivas y bloque `@code`; servicios, con `@inject`

📌 **Ejemplo real:** Instagram y su contador de likes: un dato cambia y la pieza se repinta sola.

#### Punto 04: componentes reutilizables

- Baja con datos (`[Parameter]`), sube con avisos (`EventCallback`)
- Huecos de contenido con `RenderFragment`; `@key` para que el estado siga a su elemento
- Estilos aislados en `.razor.css` con `::deep`

📌 **Ejemplo real:** Discord y sus cuatro zonas, cada una con su pieza y su contrato.

#### Punto 05: enlazado de datos y eventos

- `@bind` en dos sentidos con su evento configurable (`@bind:event`, `@bind:after`)
- Eventos del navegador con sus manejadores y versiones asíncronas
- Estructura dinámica con `@if` y `@foreach`, quitando por referencia; expresiones cortas en la plantilla

📌 **Ejemplo real:** El buscador de YouTube, que afina con cada tecla sin enviar nada.

### Parte 2: navegación y ejecución

#### Punto 06: enrutamiento, maquetas y navegación

- `@page` convierte componente en dirección; el `Router` casea la URL y entrega su `RouteView`
- Parámetros de ruta con restricciones (`{Id:long}`), query con `[SupplyParameterFromQuery]`
- `NavLink` con su `active` y `NavigateTo` sin recargas; maqueta con `@Body` y secciones
- La 404 con `NotFoundPage` en dos puertas: enrutador y middleware de códigos

📌 **Ejemplo real:** YouTube: la ruta dice que se abre el reproductor y la query, qué vídeo.

#### Punto 07: servidor, circuitos y SignalR

- La lógica vive en el servidor; el navegador avisa y aplica diferencias
- El circuito es la sesión de cada pestaña: guarda componentes y estado mientras dure
- SignalR por debajo: eventos suben, lotes de render bajan, latidos en las dos direcciones
- F5 es circuito nuevo; reconexión a tiempo con estado, si no, estado fuera

📌 **Ejemplo real:** El chat de un directo: la conversación viva sin recargar nunca.

#### Punto 08: WebAssembly y consumo de APIs

- Arranque: HTML con splash, descarga del motor y de tus DLL, `Program.cs` en el navegador
- `HttpClient` con sus tres estados: cargando, dato y error traducido
- Descarga con caché por huella; PWA instalable que arranca sin red (los ficheros, no tus datos)
- La lógica que baja, se puede leer con F12: lo sensible se queda en el servidor

📌 **Ejemplo real:** AulaChat, cliente que baja su programa y habla con su servidor con tres segundos de espera.

#### Punto 09: convivencia con páginas y controladores

- `<component type render-mode param-...>` mete piezas en páginas Razor y vistas MVC
- Cinco modos para el embebido; `ServerPrerendered` es el de casa
- Preparación única: `_Imports.razor`, `HeadOutlet` y script en la maqueta, `AddServerSideBlazor` y `MapBlazorHub`
- Migrar por partes: lo nuevo como componente, lo interactivo primero, lo viejo al tocarse

📌 **Ejemplo real:** Amazon: página de servidor de toda la vida con un carrusel vivo dentro.

### Parte 3: interfaz viva

#### Punto 10: formularios y validación

- `EditForm` con `DataAnnotationsValidator` y campos `Input*`; solo envía con `OnValidSubmit`
- La validación corre donde vive el componente, y en el servidor se repite (respuesta **422**)
- Mensajes junto al campo, resumen arriba, foco con `FocusAsync`; ficheros con `InputFile` y límite
- `EditContext` y `OnFieldChanged` sostienen el estado en vivo mientras se teclea

📌 **Ejemplo real:** Amazon guardando una dirección: avisos pegados al campo y envío solo al completo.

#### Punto 11: interoperabilidad con JavaScript

- `IJSRuntime` de C# a JavaScript; `[JSInvokable]` y `DotNetObjectReference` de vuelta
- Módulos ES importados desde `OnAfterRender(primerPintado)`
- Sin interop en prerender; llamadas por gesto, no por tecla; `JSException` traducida a aviso

📌 **Ejemplo real:** AulaChat y sus funciones de scroll y foco, llamadas desde C#.

#### Punto 12: comunicación multinivel y store

- La cascada (`CascadingValue`/`[CascadingParameter]`) baja datos; la profundidad, se paga
- Store central: fuente única, lectura por suscripción, escritura por acciones
- Persistencia por huésped: base de datos para datos, almacén del navegador para comodidades
- Servicio si no hay estado, cascada si baja, store si hay estado que cambia

📌 **Ejemplo real:** La cesta de Amazon: una sola cesta que miran cabecera, producto y checkout.

### Parte 4: terceros, híbrido y seguridad

#### Punto 13: servicios de terceros

- Mashup: una pantalla con datos de muchos orígenes que el usuario no descompone
- Tiempos de espera, fallo por fuente y degradación elegante; claves en el servidor; CORS y **429**
- DiceBear con respaldo de iniciales; mapa con LibMan y su `redimensionar()`
- Cuenta externa: redirección y canje entre servidores

📌 **Ejemplo real:** AulaChat con sus avatares de DiceBear y sus iniciales de emergencia.

#### Punto 14: aplicaciones híbridas y huéspedes

- Híbrido es salir del navegador: la misma biblioteca en varias casas
- La RCL comparte componentes, stores y estilos (`_content/...`); cada huésped, su arranque y su config
- Capacidades como interfaz: la biblioteca pide, el huésped implementa

📌 **Ejemplo real:** AulaChat, con su biblioteca montada en el navegador y en su ventana.

#### Punto 15: BlazorWebView en escritorio

- El control que pinta componentes sobre WebView2 dentro de una ventana de Windows
- Proyecto WPF con SDK Razor, TFM con versión de Windows y `AddWpfBlazorWebView()`
- El proveedor de servicios, antes que la ventana; `HostPage` con `blazor.webview.js`

📌 **Ejemplo real:** La ventana de escritorio de AulaChat, con la misma biblioteca de siempre.

#### Punto 16: autenticación en componentes

- El estado de Identity baja en cascada con `CascadingAuthenticationState`
- `AuthorizeView` pinta por usuario, rol o política sin `if` a mano
- Candado de ruta con `AuthorizeRouteView` y `@attribute [Authorize]`
- Cookie para mismo origen; token para cliente separado, con su riesgo de almacenamiento

📌 **Ejemplo real:** Tu banco, que sabe quién eres en todas sus pantallas sin que se lo pases.

### Parte 5: calidad y entrega

#### Punto 17: pruebas y depuración

- Se prueba el comportamiento con bUnit: `RenderComponent`, `Find` y sus disparos
- Servicios falsos contra la interfaz; las stores, con acción y observable
- Tres frentes de depuración: servidor con depurador, navegador con F12, escritorio con salida
- `ErrorBoundary` por zonas con su `Reintentar`

📌 **Ejemplo real:** AulaChat con su `StoreFalsa`, pidiendo a sus componentes todo lo que quieren oír.

#### Punto 18: optimización del rendimiento

- Mide antes de optimizar: causas de pintado de más y sus palancas
- `Virtualize` para listas inmensas; `BlazorWebAssemblyLazyLoad` con `OnNavigateAsync`
- Poda y AOT con números comparados; la memoria, con `Dispose` y caducidad

📌 **Ejemplo real:** Google Sheets, que pinta las celdas del área visible y no el millón.

#### Punto 19: documentación y despliegue

- `///` en parámetros y avisos, con ejemplo copiable en el catálogo
- Accesibilidad: semántica real, etiquetas ligadas, foco y texto alternativo
- Publicar: servidor a ejecutable o contenedor, cliente a sitio estático, escritorio a `.exe`

📌 **Ejemplo real:** La documentación de AulaChat, con su carpeta `docs/` explicando cada pieza.

## 20.3. Herramientas y perfiles

### SDK y CLI

- **`dotnet new blazor` / `blazorwasm`**: crear las aplicaciones con sus modos (`-int`, `-p`, `-au`)
- **`dotnet new razorclasslib` / `wpf` / `nunit`**: la biblioteca compartida, el huésped y los tests
- **`dotnet build` / `run` / `watch`**: compilar, ejecutar y desarrollar con recarga
- **`dotnet publish`**: publicar por modo; `-r win-x64` para el escritorio
- **`dotnet test`**: los tests de componentes y de stores
- **`libman`**: las librerías del cliente (con `dotnet tool install -g Microsoft.Web.LibraryManager.Cli`)

### NuGet (paquetes habituales)

- **`bunit`**, **NUnit**, **FluentAssertions**, **Moq**, **coverlet.collector**: la caja de pruebas
- **`System.Reactive`**: la capa reactiva de las stores
- **`Microsoft.AspNetCore.Components.WebView.Wpf`**: el `BlazorWebView` del escritorio
- **`Microsoft.AspNetCore.Authentication.Google`**: entrada con cuenta externa

### IDE

- **JetBrains Rider**: el IDE principal de la casa, con su depurador para los tres frentes
- **Visual Studio** y **Visual Studio Code**: alternativas; el navegador, con su **F12** de siempre

## 20.4. Errores comunes a evitar

| Error | Por qué está mal | Cómo evitarlo |
|---|---|---|
| La pantalla no abre por URL | Le falta `@page` | Directiva de ruta en cada pantalla que se pida |
| El embebido pinta pero no obedece | Falta `MapBlazorHub` o el script en la maqueta | El orden del 9.2, comprobado al arrancar |
| Se pierde el estado al recargar | Vivía en el circuito o en la store | Persistir lo que importa en su sitio |
| Pintadas sin parar | Estado cambiado en `OnAfterRender` | Estado solo en manejadores |
| Fugas de memoria | Suscripciones o referencias sin liberar | `Dispose` / `DisposeAsync` siempre |
| Ventana de escritorio en blanco | SDK plano en el proyecto WPF | `Microsoft.NET.Sdk.Razor` y TFM con versión de Windows |
| Clave de tercero en el cliente | Cualquiera la lee con F12 | En el servidor o en `user-secrets` |
| Solo validación en el cliente | Es manipulable | Revalidar en el servidor y responder **422** |
| Estado que se cambia de fila | Lista sin `@key` | Clave por elemento en toda lista que cambia |
| Interop que revienta al abrir | No hay navegador en el prerender | Interop en `OnAfterRender` con `primerPintado` |

## 20.5. Checklist de supervivencia

Antes de dar por cerrado el tema, asegúrate de poder responder **SÍ** a estas preguntas:

### Parte 1: modelos de componentes

- [ ] ¿Sabes qué es un componente y qué tres partes tiene?
- [ ] ¿Puedes nombrar los cuatro modos de render y decir dónde corre cada uno?
- [ ] ¿Sabes qué es un circuito y qué sobrevive a F5?
- [ ] ¿Sabes montar un `EditForm` que solo envíe con los datos validados?

### Parte 2: navegación y ejecución

- [ ] ¿Sabes qué hace `@page` y qué pasa si no la pones?
- [ ] ¿Sabes leer una URL y señalar su ruta, su query y su identificador?
- [ ] ¿Sabes por qué el modo servidor manda diferencias y no la página entera?
- [ ] ¿Sabes meter un componente en una página Razor y en una vista MVC?

### Parte 3: interfaz viva

- [ ] ¿Sabes llamar a JavaScript y volver a C# en las dos direcciones?
- [ ] ¿Sabes por qué la interop no funciona durante el prerender?
- [ ] ¿Sabes cuándo toca servicio inyectado, cuándo cascada y cuándo store?
- [ ] ¿Sabes qué debe guardarse en base de datos y qué en el navegador?

### Parte 4: terceros, híbrido y seguridad

- [ ] ¿Sabes qué es un mashup y qué le pides a un tercero antes de usarlo?
- [ ] ¿Sabes por qué una clave nunca puede viajar al navegador?
- [ ] ¿Sabes qué comparte una biblioteca RCL y qué es de cada huésped?
- [ ] ¿Sabes por qué un botón oculto no protege nada?

### Parte 5: calidad y entrega

- [ ] ¿Sabes montar un componente con bUnit y ponerle un servicio falso?
- [ ] ¿Sabes qué mirar en cada frente de depuración?
- [ ] ¿Sabes qué palanca tocar cuando la interfaz pinta de más?
- [ ] ¿Sabes qué sale de `dotnet publish` en cada modo?

> 🔧 **Truco:** si alguna respuesta te hace dudar, no vuelvas a leer el resumen: abre directamente ese punto. El resumen es el mapa; el punto, el terreno.

## 20.6. Glosario de términos

| Término | Definición |
|---------|------------|
| **Componente** | Pieza de interfaz con plantilla, estado y comportamiento, en un fichero `.razor` |
| **Render mode** | Dónde y cuándo se ejecuta un componente: estático, servidor, cliente o auto |
| **Prerender** | Pintado inicial en el servidor mientras el cliente se prepara |
| **Circuito** | Sesión viva de un usuario en el modo servidor, con sus componentes y estado |
| **Lote de render** | Conjunto de diferencias que viajan al navegador tras un manejador |
| **Store** | Fuente única de estado con lectura por suscripción y escritura por acciones |
| **Cascada** | Valor que baja por la rama con `CascadingValue` sin que los intermedios lo pasen |
| **Interop** | Frontera entre C# y JavaScript, en las dos direcciones |
| **RCL** | Biblioteca de clases de Razor: componentes compartidos por varios huéspedes |
| **Huésped** | El contenedor que arranca y sirve la interfaz: navegador, escritorio o dispositivo |
| **BlazorWebView** | Control de escritorio que pinta componentes sobre WebView2 |
| **Mashup** | Pantalla compuesta con datos de orígenes distintos |
| **PWA** | Aplicación web instalable que puede arrancar sin red con su trabajador de servicio |
| **`AuthorizeView`** | Componente que pinta distinto según usuario, rol o política |
| **Token** | Credencial que el cliente lleva en cada petición cuando no hay sesión por cookie |
| **Virtualización** | Pintado de solo lo visible en listas largas, pidiendo datos por trozos |

## 20.7. Ejercicios de repaso

1. **Las tres casas:** dibuja servidor, cliente e híbrido y anota en cada una qué viaja por la red, dónde corre la lógica y quién paga la carga.
2. **Anatomía:** abre cualquier componente de tu proyecto y señala sus tres partes con su línea de código.
3. **El ciclo:** escribe en papel las cuatro fases de una petición de componente y di en qué fase está la página cuando la ves en F12.
4. **Formulario:** monta un alta con `EditForm`, tres campos con su `ValidationMessage` y comprueba que un envío inválido no genera petición.
5. **Frontera:** llama a una función de JavaScript desde C# y vuelve a C# con `[JSInvokable]`; anota en qué momento exacto se libera la referencia.
6. **Store:** pasa un contador a una store y sincónala con tres piezas sin parentesco; comprueba que F5 la pone a cero.
7. **Terceros:** integra un servicio externo con tiempo de espera y respaldo; simula su caída y describe qué ve el usuario.
8. **Candado:** protege una pantalla con `@attribute [Authorize]` y comprueba la redirección tecleando la URL sin entrar.
9. **Medidas:** recuenta los nodos de tu listado antes y después de `Virtualize` y anota las dos cifras.
10. **Entrega:** publica los tres modos y anota qué carpeta sale en cada uno y qué necesita el equipo destino.

## 20.8. ¿Qué viene después?

En la **UD05: Desarrollo de Servicios Web en JVM** cambias de stack, pero no de oficio: los servicios, la calidad y la entrega se hacen con otras herramientas y con la misma disciplina.

| Punto de UD04 | Se usa en UD05 para |
|---------------|---------------------|
| **Arquitectura y HTTP (01)** | Los fundamentos de cliente y servidor que cualquier stack respeta |
| **Modos de render (02)** | El mapa de dónde corre qué, aplicable a cualquier tecnología |
| **Consumo de APIs (08)** | El cliente HTTP contra servicios, hoy en C#, allí en Java |
| **Formularios y validación (10)** | Las mismas reglas de validación, en otro lenguaje |
| **Autenticación (16)** | Usuarios, roles y tokens: mismo contrato, otra API |
| **Pruebas y despliegue (17-19)** | La misma disciplina de calidad, publicación y contenedor |

📌 **Ejemplo real:** El mashup y la validación que montaste aquí: cliente HTTP, errores de red traducidos y servidor que revalida, volverás a construirlos con las herramientas de Java.

## 20.9. Mapa de conexiones entre temas

```mermaid
graph LR
    UD01[UD01: Introducción al Desarrollo en Servidor] --> UD02[UD02: Desarrollo de Servicios Web en .NET]
    UD02 --> UD03[UD03: Desarrollo de Páginas Web Dinámicas en .NET]
    UD03 --> UD04[UD04: Aplicaciones Web Híbridas y Componentes de Servidor en .NET]
    UD04 --> UD05[UD05: Desarrollo de Servicios Web en JVM]

    UD01 -.->|HTTP, arquitecturas y C#| UD02
    UD02 -.->|servicios, EF Core y configuración| UD03
    UD03 -.->|Razor, MVC, páginas y despliegue| UD04
    UD04 -.->|componentes e interacción en la web| UD05

    style UD01 fill:#4CAF50,color:#fff
    style UD02 fill:#2196F3,color:#fff
    style UD03 fill:#FF9800,color:#fff
    style UD04 fill:#9C27B0,color:#fff
    style UD05 fill:#f44336,color:#fff
```
