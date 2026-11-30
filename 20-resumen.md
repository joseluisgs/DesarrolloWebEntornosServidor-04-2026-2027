- [20. Resumen y conclusiones](#20-resumen-y-conclusiones)
  - [20.1. Mapa conceptual de la unidad](#201-mapa-conceptual-de-la-unidad)
  - [20.2. Conceptos clave](#202-conceptos-clave)
    - [Plantillas y comandos de Blazor](#plantillas-y-comandos-de-blazor)
    - [Arquitectura de componentes](#arquitectura-de-componentes)
    - [El modelo unificado](#el-modelo-unificado)
    - [Anatomía de un componente](#anatomía-de-un-componente)
    - [Componentes reutilizables](#componentes-reutilizables)
    - [Enlazado de datos y eventos](#enlazado-de-datos-y-eventos)
    - [Enrutamiento, maquetas y navegación](#enrutamiento-maquetas-y-navegación)
    - [Blazor en el servidor](#blazor-en-el-servidor)
    - [Blazor WebAssembly](#blazor-webassembly)
    - [Convivencia con páginas y controladores](#convivencia-con-páginas-y-controladores)
    - [Formularios y validación](#formularios-y-validación)
    - [Interoperabilidad con JavaScript](#interoperabilidad-con-javascript)
    - [Comunicación multinivel y store](#comunicación-multinivel-y-store)
    - [Servicios de terceros](#servicios-de-terceros)
    - [Aplicaciones híbridas y huéspedes](#aplicaciones-híbridas-y-huéspedes)
    - [BlazorWebView en escritorio](#blazorwebview-en-escritorio)
    - [Autenticación en componentes](#autenticación-en-componentes)
    - [Pruebas y depuración](#pruebas-y-depuración)
    - [Optimización del rendimiento](#optimización-del-rendimiento)
    - [Documentación y despliegue](#documentación-y-despliegue)
  - [20.3. Herramientas y perfiles](#203-herramientas-y-perfiles)
    - [SDK y CLI](#sdk-y-cli)
    - [NuGet (paquetes habituales)](#nuget-paquetes-habituales)
    - [IDE](#ide)
  - [20.4. Errores comunes a evitar](#204-errores-comunes-a-evitar)
  - [20.5. Checklist de supervivencia](#205-checklist-de-supervivencia)
  - [20.6. Glosario de términos](#206-glosario-de-términos)
  - [20.7. Ejercicios de repaso](#207-ejercicios-de-repaso)
  - [20.8. ¿Qué viene después?](#208-qué-viene-después)
  - [20.9. Mapa de conexiones entre temas](#209-mapa-de-conexiones-entre-temas)



# 20. Resumen y conclusiones

> 💡 **Punto de partida:** Has recorrido la unidad entera, desde la primera pieza de interfaz hasta la ventana instalada en el escritorio. Este resumen consolida todo en una sola mirada.

Hemos visto la teoría completa de aplicaciones web híbridas y componentes en .NET. Este punto consolida todos los conceptos en una sola mirada.

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales de la unidad
- Consolidar el vocabulario técnico
- Tener una referencia rápida de todos los puntos

## 20.1. Mapa conceptual de la unidad

```mermaid
graph TD
    UD04[UD04: Componentes e Híbridos en .NET] --> COM[Plantillas y Comandos]
    UD04 --> ARQ[Arquitectura de Componentes]
    UD04 --> MOD[Modelo Unificado]
    UD04 --> ANA[Anatomía de un Componente]
    UD04 --> REU[Componentes Reutilizables]
    UD04 --> ENL[Enlazado y Eventos]
    UD04 --> RUT[Enrutamiento]
    UD04 --> SRV[Blazor Servidor]
    UD04 --> WASM[WebAssembly]
    UD04 --> CONV[Convivencia]
    UD04 --> FORM[Formularios]
    UD04 --> INTER[Interop JavaScript]
    UD04 --> STORE[Store Central]
    UD04 --> TERC[Terceros]
    UD04 --> HIB[Híbridos]
    UD04 --> WPF[BlazorWebView]
    UD04 --> AUTH[Autenticación]
    UD04 --> PRUE[Pruebas]
    UD04 --> REND[Rendimiento]
    UD04 --> DOC[Documentación y Despliegue]

    COM --> C1[dotnet new y publish]
    COM --> C2[LibMan y npm]
    ARQ --> A1[Tres casas: servidor, cliente, híbrido]
    ARQ --> A2[Ciclo: recibido, renderizado, enviado]
    MOD --> M1[Cuatro modos de render]
    MOD --> M2[Prerender y blazor.web.js]
    ANA --> AN1[Plantilla, Estado, Comportamiento]
    ANA --> AN2[OnInitialized y Dispose]
    REU --> R1[Parameter y EventCallback]
    REU --> R2[RenderFragment y @key]
    ENL --> E1[Bind en dos sentidos]
    ENL --> E2[Estructura con @if y @foreach]
    RUT --> RU1[@page y Router]
    RUT --> RU2[Layout y secciones]
    SRV --> S1[Circuito y SignalR]
    SRV --> S2[Desconexiones y coste]
    WASM --> W1[Arranque y consumo de APIs]
    WASM --> W2[PWA y caché con huella]
    CONV --> CO1[Component Tag Helper]
    CONV --> CO2[Migrar por partes]
    FORM --> F1[EditForm y validación]
    FORM --> F2[InputFile y EditContext]
    INTER --> I1[IJSRuntime]
    INTER --> I2[JSInvokable y módulos ES]
    STORE --> ST1[Cascada y store]
    STORE --> ST2[Persistencia por huésped]
    TERC --> TE1[DiceBear y mapa]
    TERC --> TE2[Cuentas externas]
    HIB --> HI1[RCL y _content]
    HIB --> HI2[Capacidades por huésped]
    WPF --> WP1[Proyecto WPF con SDK Razor]
    WPF --> WP2[Ventana con HostPage]
    AUTH --> AU1[AuthorizeView]
    AUTH --> AU2[Rutas y tokens]
    PRUE --> PR1[bUnit y store falsa]
    PRUE --> PR2[ErrorBoundary]
    REND --> RE1[Virtualize]
    REND --> RE2[Carga diferida y AOT]
    DOC --> D1[XMLDoc y accesibilidad]
    DOC --> D2[Tres entregas publicadas]

    style UD04 fill:#2196F3,color:#fff
    style COM fill:#4CAF50,color:#fff
    style ARQ fill:#4CAF50,color:#fff
    style MOD fill:#4CAF50,color:#fff
    style ANA fill:#4CAF50,color:#fff
    style REU fill:#4CAF50,color:#fff
    style ENL fill:#4CAF50,color:#fff
    style RUT fill:#FF9800,color:#fff
    style SRV fill:#FF9800,color:#fff
    style WASM fill:#FF9800,color:#fff
    style CONV fill:#FF9800,color:#fff
    style FORM fill:#2196F3,color:#fff
    style INTER fill:#2196F3,color:#fff
    style STORE fill:#2196F3,color:#fff
    style TERC fill:#9C27B0,color:#fff
    style HIB fill:#9C27B0,color:#fff
    style WPF fill:#9C27B0,color:#fff
    style AUTH fill:#9C27B0,color:#fff
    style PRUE fill:#607D8B,color:#fff
    style REND fill:#607D8B,color:#fff
    style DOC fill:#607D8B,color:#fff
```

## 20.2. Conceptos clave

### Plantillas y comandos de Blazor
- **Plantillas `blazor` y `blazorwasm`:** con sus opciones `-int`, `-p` y `-au`; también `razorclasslib`, `wpf` y `nunit`
- **Órdenes diarias:** `build`, `run --project`, `watch`, `publish`, `test` y `format`
- **LibMan y npm:** el CSS y el JavaScript del cliente; las herramientas, con `dotnet tool`

### Arquitectura de componentes
- **Componente frente a página:** el componente guarda estado y vive más allá de la petición; la página solo pinta
- **Tres casas:** la lógica puede vivir en el servidor, en el cliente o en un huésped propio
- **El servidor:** máquina encendida que atiende peticiones HTTP; que la lógica corra ahí significa que tus métodos se ejecutan en él y el navegador solo pinta
- **WebAssembly:** formato de instrucciones binarias que el navegador ejecuta en su máquina virtual; no es lenguaje ni framework, es la plataforma donde corre el cliente Blazor
- **Redirección de ejecución:** el servidor devuelve un documento terminado o devuelve un proceso vivo
- **Ciclo de una petición:** recibido, renderizado, enviado y vuelta a pintar

### El modelo unificado
- **Un proyecto, cuatro modos:** Static SSR, Interactive Server, Interactive WebAssembly e Interactive Auto
- **`@rendermode`:** la etiqueta que decide el modo página a página
- **Prerender:** el servidor pinta mientras el cliente se levanta; `blazor.web.js` arranca la fiesta
- **.NET 10:** el script va con huella y la plantilla trae `NotFound.razor` y su `ReconnectModal`

### Anatomía de un componente
- **Las tres partes:** plantilla con `@if` y `@foreach`, estado que obliga a repintar y comportamiento con manejadores
- **Ciclo de vida:** `OnInitialized`, `OnParametersSet`, `OnAfterRender` y `Dispose`
- **Repintado:** comparación de árboles; `StateHasChanged` solo llegando de fuera del manejador
- **Declaración:** `[Parameter]`, directivas y bloque `@code`; los servicios, con `@inject`

### Componentes reutilizables
- **Baja con datos, sube con avisos:** `[Parameter]` hacia abajo y `EventCallback` hacia arriba
- **Huecos de contenido:** `RenderFragment` para lo que otro componente escribe dentro
- **`@key`:** la identidad que mantiene el estado pegado a su elemento en las listas
- **Estilos aislados:** `.razor.css` con alcance propio y `::deep` para lo del hijo

### Enlazado de datos y eventos
- **`@bind`:** los dos sentidos con su evento configurable (`@bind:event`, `@bind:after`)
- **Eventos del navegador:** `@onclick`, `@oninput` y `@onkeydown` con sus manejadores asíncronos
- **Estructura dinámica:** `@if` y `@foreach` añaden y quitan; se quita por referencia, no por índice
- **Expresiones:** se calculan en cada pintada; lo que crece, sube a `@code`

### Enrutamiento, maquetas y navegación
- **`@page`:** convierte el componente en dirección; el `Router` casea la URL y entrega su `RouteView`
- **Parámetros y query:** restricciones como `{Id:long}` y `[SupplyParameterFromQuery]`
- **Navegación sin recargas:** `NavLink` con su `active` y `NavigateTo` con la navegación mejorada
- **Maqueta y secciones:** `@Body`, `@layout` excepcional y `SectionOutlet` con `SectionContent`
- **La 404:** `NotFoundPage` para la ruta y el middleware para la dirección tecleada

### Blazor en el servidor
- **Circuito:** la sesión viva de una pestaña, con sus componentes y su estado
- **Lo que viaja:** eventos que suben y lotes de render que bajan, con latidos en las dos direcciones
- **Desconexiones:** reconexión a tiempo con estado; si se pasa, circuito nuevo y estado fuera
- **Coste:** no se paga al cargar: se paga en memoria por cada circuito abierto

### Blazor WebAssembly
- **Arranque:** HTML con splash, descarga del motor y de tus DLL, `Program.cs` en el navegador
- **API desde el componente:** `HttpClient` con sus tres estados: cargando, dato y error traducido
- **Descarga y caché:** direcciones con huella; PWA instalable que arranca sin red los ficheros, no tus datos
- **La lógica que baja, se puede leer con F12:** lo sensible se queda en el servidor

### Convivencia con páginas y controladores
- **La etiqueta `<component>`:** con `type`, `render-mode` y `param-` para meter piezas en páginas y vistas
- **Cinco modos para el embebido:** `ServerPrerendered` es el de casa
- **Preparación única:** `_Imports.razor`, `HeadOutlet` y script en la maqueta, `AddServerSideBlazor` y `MapBlazorHub`
- **Migrar por partes:** lo nuevo como componente, lo interactivo primero, lo viejo al tocarse

### Formularios y validación
- **`EditForm`:** con `DataAnnotationsValidator` y campos `Input*`; solo envía con `OnValidSubmit`
- **Dónde se valida:** donde vive el componente, y en el servidor otra vez antes de guardar con **422**
- **Mensajes y foco:** `ValidationMessage` junto al campo, `ValidationSummary` arriba y `FocusAsync` al error
- **Ficheros:** `InputFile` con su límite en cliente y la validación real en recepción
- **`EditContext`:** `OnFieldChanged` sostiene el estado en vivo mientras se teclea

### Interoperabilidad con JavaScript
- **`IJSRuntime`:** `InvokeAsync` e `InvokeVoidAsync` de C# a JavaScript
- **La vuelta:** `[JSInvokable]` con `DotNetObjectReference`, liberado en el desmontaje
- **Módulos ES:** importados desde `OnAfterRender` con `primerPintado`
- **Precauciones:** sin interop durante el prerender, llamadas por gesto y `JSException` traducida a aviso

### Comunicación multinivel y store
- **Cascada:** `CascadingValue` y `[CascadingParameter]` bajan datos; la profundidad, se paga
- **Store central:** fuente única, lectura por suscripción y escritura por acciones
- **Persistencia:** base de datos para datos; el almacén del huésped, para comodidades
- **La elección:** servicio si no hay estado, cascada si baja, store si hay estado que cambia

### Servicios de terceros
- **Mashup:** una pantalla con datos de orígenes distintos que el usuario no descompone
- **Frente al tercero:** tiempo de espera, fallo por fuente y degradación elegante
- **Claves y CORS:** la clave vive en el servidor; el CORS lo autoriza el tercero o pasas por tu API
- **DiceBear y el mapa:** respaldo de iniciales y `redimensionar()` cuando cambia el hueco
- **Cuenta externa:** redirección y canje entre servidores; la contraseña nunca pasa por tu app

### Aplicaciones híbridas y huéspedes
- **Híbrido:** salir del navegador; la misma biblioteca de componentes en varias casas
- **La RCL:** componentes, stores y estilos compartidos por la ruta `_content/...`
- **Cada huésped:** su arranque, su configuración y sus servicios; nada de eso se comparte
- **Capacidades como interfaz:** la biblioteca pide y el huésped implementa y registra

### BlazorWebView en escritorio
- **El control:** `BlazorWebView` pinta componentes sobre WebView2 dentro de la ventana
- **El proyecto:** SDK Razor, TFM con versión de Windows y `AddWpfBlazorWebView()` antes que la ventana
- **El arranque:** proveedor de servicios construido primero y la ventana después
- **Los recursos:** `wwwroot` propio, `_content/...` de la biblioteca y `blazor.webview.js`

### Autenticación en componentes
- **El estado que baja:** `CascadingAuthenticationState` reparte quién es el usuario
- **`AuthorizeView`:** pinta por usuario, rol o política sin un solo `if` a mano
- **Candado de ruta:** `AuthorizeRouteView` con `@attribute [Authorize]` para quien teclea la dirección
- **Cookie o token:** mismo origen con cookie; cliente separado con `Authorization: Bearer`

### Pruebas y depuración
- **bUnit:** `RenderComponent`, `Find` y sus disparos montan la pieza sin navegador
- **Falsos:** servicios y stores de mentira contra la interfaz, puestos antes de montar
- **Tres frentes:** servidor con depurador, navegador con F12 y escritorio con su salida
- **`ErrorBoundary`:** atrapa su rama, pinta su `ErrorContent` y se recupera con `Recover`

### Optimización del rendimiento
- **Mide antes:** pintadas de más, listas inmensas y peso de descarga, con número en la mano
- **Virtualización:** la lista pinta solo lo visible y pide datos por trozos
- **Carga diferida:** `BlazorWebAssemblyLazyLoad` con `OnNavigateAsync` y `LazyAssemblyLoader`
- **Poda y AOT:** menos peso contra más tiempo de compilación; se comparan y se dejan si compensan
- **Memoria:** derivado calculado, red caducada y suscripciones con su `Dispose`

### Documentación y despliegue
- **Contrato documentado:** `///` en parámetros y avisos, con ejemplo copiable en el catálogo
- **Accesibilidad:** semántica real, etiquetas ligadas, foco con dirección y texto alternativo
- **Publicar por modo:** servidor a ejecutable o contenedor, cliente a sitio estático, escritorio a `.exe`
- **Sobre lo publicado:** se comprueba siempre en la carpeta de `publish`, no en la de desarrollo

## 20.3. Herramientas y perfiles

### SDK y CLI
- **`dotnet new`**: Crea proyectos a partir de plantillas (`blazor`, `blazorwasm`, `razorclasslib`, `wpf`, `nunit`)
- **`dotnet build`**: Compila y avisa de errores y advertencias
- **`dotnet run`**: Compila si hace falta y arranca la aplicación; necesita `--project` con varios proyectos
- **`dotnet watch`**: Arranca y reconstruye al guardar un fichero
- **`dotnet publish`**: Deja una carpeta lista para el servidor o un sitio estático
- **`dotnet test`**: Ejecuta las pruebas; admite `--filter` y `--collect` de cobertura
- **`dotnet tool install -g`**: Herramientas globales como LibMan
- **`libman init/install/restore`**: Librerías del cliente en `libman.json`
- **`npm init/install/audit`**: El camino del cliente cuando hay build de por medio

### NuGet (paquetes habituales)
- **bUnit** - Monta componentes en memoria para probarlos sin navegador
- **NUnit** + **NUnit3TestAdapter** + **Microsoft.NET.Test.Sdk** - Motor de pruebas
- **FluentAssertions** - Aserciones legibles en las pruebas
- **Moq** - Servicios falsos contra la interfaz
- **coverlet.collector** - Cobertura de código
- **System.Reactive** - La capa reactiva de las stores centrales
- **Microsoft.AspNetCore.Components.WebView.Wpf** - El `BlazorWebView` del escritorio
- **Microsoft.AspNetCore.Authentication.Google** - Entrada con cuenta externa

### IDE
- **JetBrains Rider:** IDE principal del ciclo, para C# y .NET; de la misma familia que IntelliJ, PyCharm, CLion y WebStorm
- **Visual Studio Code:** alternativa ligera y multiplataforma, con las mismas ideas de depuración

## 20.4. Errores comunes a evitar

| Error | Por qué está mal | Cómo evitarlo |
|-------|------------------|---------------|
| Pantalla sin `@page` | No se puede pedir en la barra de direcciones | Directiva de ruta en cada pantalla |
| Componente embebido que pinta y no obedece | Falta `MapBlazorHub` o el script en la maqueta | El orden del punto 9.2, comprobado al arrancar |
| Estado guardado solo en el circuito | F5 es un circuito nuevo y se pierde | Persistir lo que importa en su sitio |
| Estado cambiado dentro de `OnAfterRender` | Bucle de pintadas sin parar | Estado solo en manejadores |
| Suscripciones y referencias sin liberar | Fugas de memoria silenciosas | `Dispose` y `DisposeAsync` siempre |
| Proyecto WPF con SDK plano | No hay manifiesto de ficheros estáticos y la ventana sale en blanco | `Microsoft.NET.Sdk.Razor` y TFM con versión de Windows |
| Clave de tercero escrita en el cliente | Cualquiera la lee con F12 | En el servidor o en `user-secrets` en desarrollo |
| Validar solo en el cliente | Es manipulable con F12 o a peticiones | Revalidar en el servidor y responder **422** |
| Lista sin `@key` | El estado se cambia de fila al reordenar | Clave por elemento en toda lista que cambia |
| Interop llamada durante el prerender | No hay navegador y revienta la `JSException` | `OnAfterRender` con `primerPintado` |
| Claves y URLs dentro de la biblioteca | El huésped de al lado no puede usarlas | La biblioteca pide por interfaz; el huésped, configura |
| Botón hecho de `div` con `@onclick` | Inoperable con teclado e invisible para el lector | Elementos nativos: `button`, etiquetas ligadas |

## 20.5. Checklist de supervivencia

Antes de dar por cerrado el tema, asegúrate de poder responder **SÍ** a estas preguntas:

- [ ] ¿Distingo una página de un componente y nombro sus tres partes?
- [ ] ¿Nombro los cuatro modos de render y digo dónde corre cada uno?
- [ ] ¿Sigo el ciclo de una petición y sé qué sobrevive a F5 en el modo servidor?
- [ ] ¿Monto un `EditForm` que solo envía con los datos validados?
- [ ] ¿Doy dirección con `@page` y leo una URL con su ruta, su query y su identificador?
- [ ] ¿Explico por qué el modo servidor manda diferencias y no la página entera?
- [ ] ¿Meto un componente en una página Razor y en una vista de controlador?
- [ ] ¿Protejo una pantalla y sé qué ve alguien que teclea su dirección sin entrar?
- [ ] ¿Llamo a JavaScript y vuelvo a C# en las dos direcciones con sus recursos liberados?
- [ ] ¿Explico por qué la interop no funciona durante el prerender?
- [ ] ¿Elijo entre servicio, cascada y store para un estado concreto?
- [ ] ¿Sé qué va a base de datos y qué al almacén del navegador?
- [ ] ¿Integro un tercero con tiempo de espera, fallo por fuente y respaldo?
- [ ] ¿Mantengo las claves fuera del cliente y respeto CORS y límites?
- [ ] ¿Reparto componentes entre biblioteca y huéspedes sin preguntas de plataforma?
- [ ] ¿Monto un `BlazorWebView` que arranca con su proveedor antes que la ventana?
- [ ] ¿Pruebo componentes con bUnit y pongo servicios falsos por delante?
- [ ] ¿Depuro en los tres frentes: servidor, navegador y escritorio?
- [ ] ¿Mido antes de optimizar: cuento nodos, pintadas y peso?
- [ ] ¿Publico los tres modos y sé qué necesita el equipo destino de cada uno?

> 🔧 **Truco:** la mejor forma de aprender es practicando: no leas solo los apuntes, abre el IDE, monta el proyecto del punto y pásate la comprobación con `curl` o con F12 hasta que la respuesta sea la que esperabas.

## 20.6. Glosario de términos

| Término | Definición |
|---------|------------|
| **Componente** | Pieza de interfaz con plantilla, estado y comportamiento en un `.razor` |
| **Servidor** | Máquina encendida que atiende peticiones HTTP; en modo servidor, ahí se ejecutan tus métodos y el navegador solo pinta |
| **WebAssembly** | Formato de instrucciones binarias que el navegador ejecuta en su máquina virtual; el motor donde corre el cliente Blazor |
| **Render mode** | Dónde y cuándo se ejecuta: estático, servidor, cliente o auto |
| **Prerender** | Pintado inicial en el servidor mientras el cliente se prepara |
| **Circuito** | Sesión viva de un usuario en el modo servidor, con sus componentes y estado |
| **Lote de render** | Diferencias que viajan al navegador tras un manejador |
| **Store** | Fuente única de estado con lectura por suscripción y escritura por acciones |
| **Cascada** | Valor que baja por la rama con `CascadingValue` sin pasarlo a mano |
| **Interop** | Frontera entre C# y JavaScript, en las dos direcciones |
| **RCL** | Biblioteca de clases de Razor: componentes compartidos por varios huéspedes |
| **Huésped** | El contenedor que arranca y sirve la interfaz: navegador, escritorio o dispositivo |
| **BlazorWebView** | Control de escritorio que pinta componentes sobre WebView2 |
| **Mashup** | Pantalla compuesta con datos de orígenes distintos |
| **PWA** | Aplicación web instalable que puede arrancar sin red con su trabajador de servicio |
| **`AuthorizeView`** | Componente que pinta distinto según usuario, rol o política |
| **Token** | Credencial que el cliente lleva en cada petición cuando no hay sesión por cookie |
| **Virtualización** | Pintado de solo lo visible en listas largas, pidiendo datos por trozos |
| **`EditContext`** | El contexto que conoce cada campo del formulario y avisa de sus cambios |
| **`ErrorBoundary`** | Componente que atrapa el fallo de su rama y ofrece su salida de emergencia |
| **Carga diferida** | Ensamblados que se bajan cuando el usuario pide su pantalla |
| **Catálogo** | El listado de componentes con sus parámetros, avisos y ejemplo de uso |

## 20.7. Ejercicios de repaso

1. **Las tres casas:** dibuja servidor, cliente e híbrido y anota en cada una qué viaja por la red, dónde corre la lógica y quién paga la carga.

2. **Anatomía:** abre cualquier componente de tu proyecto y señala sus tres partes con su línea de código.

3. **El ciclo:** escribe en papel las cuatro fases de una petición de componente y di en qué fase está la página cuando la ves en F12.

4. **Formulario:** monta un alta con `EditForm`, tres campos con su `ValidationMessage` y comprueba que un envío inválido no genera petición.

5. **Frontera:** llama a una función de JavaScript desde C# y vuelve a C# con `[JSInvokable]`; anota en qué momento exacto se libera la referencia.

6. **Store:** pasa un contador a una store y sincronízala con tres piezas sin parentesco; comprueba que F5 la pone a cero.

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

> 📌 **Ejemplo real:** El mashup y la validación que montaste aquí: cliente HTTP, errores de red traducidos y servidor que revalida, volverás a construirlos con las herramientas de Java.

### Buenas prácticas

- [ ] Mide antes de optimizar y comprueba siempre sobre lo publicado, no sobre tu carpeta de desarrollo
- [ ] La clave, en el servidor; la validación, también en el servidor
- [ ] `Dispose` de todo lo que se suscribe o se abre en el arranque
- [ ] Sin estado del circuito suelto: si importa, se persiste en su sitio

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
