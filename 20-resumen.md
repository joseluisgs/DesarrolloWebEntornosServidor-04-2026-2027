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
- **Plantillas `blazor` y `blazorwasm`:** con sus opciones `-int`, `-p` y `-au`; también `razorclasslib`, `wpf` y `nunit`
- **Órdenes diarias:** `build`, `run --project`, `watch`, `publish`, `test` y `format`
- **LibMan y npm:** el CSS y el JavaScript del cliente; las herramientas, con `dotnet tool`
- 📌 **Ejemplo real:** La propia guía, que es lo que abres el día del examen antes de tocar nada.

#### Punto 01: arquitectura de componentes
- **Componente frente a página:** el componente guarda estado y vive más allá de la petición; la página solo pinta
- **Tres casas:** la lógica puede vivir en el servidor, en el cliente o en un huésped propio
- **Redirección de ejecución:** el servidor devuelve un documento terminado o devuelve un proceso vivo
- **Ciclo de una petición:** recibido, renderizado, enviado y vuelta a pintar
- 📌 **Ejemplo real:** Amazon y su carrusel: servidor para la página, componente vivo para lo que se mueve.

#### Punto 02: el modelo unificado
- **Un proyecto, cuatro modos:** Static SSR, Interactive Server, Interactive WebAssembly e Interactive Auto
- **`@rendermode`:** la etiqueta que decide el modo página a página
- **Prerender:** el servidor pinta mientras el cliente se levanta; `blazor.web.js` arranca la fiesta
- **.NET 10:** el script va con huella y la plantilla trae `NotFound.razor` y su `ReconnectModal`
- 📌 **Ejemplo real:** YouTube, con pantallas que bastan con leer y otras que responden solas.

#### Punto 03: anatomía de un componente
- **Las tres partes:** plantilla con `@if` y `@foreach`, estado que obliga a repintar y comportamiento con manejadores
- **Ciclo de vida:** `OnInitialized`, `OnParametersSet`, `OnAfterRender` y `Dispose`
- **Repintado:** comparación de árboles; `StateHasChanged` solo llegando de fuera del manejador
- **Declaración:** `[Parameter]`, directivas y bloque `@code`; los servicios, con `@inject`
- 📌 **Ejemplo real:** Instagram y su contador de likes: un dato cambia y la pieza se repinta sola.

#### Punto 04: componentes reutilizables
- **Baja con datos, sube con avisos:** `[Parameter]` hacia abajo y `EventCallback` hacia arriba
- **Huecos de contenido:** `RenderFragment` para lo que otro componente escribe dentro
- **`@key`:** la identidad que mantiene el estado pegado a su elemento en las listas
- **Estilos aislados:** `.razor.css` con alcance propio y `::deep` para lo del hijo
- 📌 **Ejemplo real:** Discord y sus cuatro zonas, cada una con su pieza y su contrato.

#### Punto 05: enlazado de datos y eventos
- **`@bind`:** los dos sentidos con su evento configurable (`@bind:event`, `@bind:after`)
- **Eventos del navegador:** `@onclick`, `@oninput` y `@onkeydown` con sus manejadores asíncronos
- **Estructura dinámica:** `@if` y `@foreach` añaden y quitan; se quita por referencia, no por índice
- **Expresiones:** se calculan en cada pintada; lo que crece, sube a `@code`
- 📌 **Ejemplo real:** El buscador de YouTube, que afina con cada tecla sin enviar nada.

### Parte 2: navegación y ejecución

#### Punto 06: enrutamiento, maquetas y navegación
- **`@page`:** convierte el componente en dirección; el `Router` casea la URL y entrega su `RouteView`
- **Parámetros y query:** restricciones como `{Id:long}` y `[SupplyParameterFromQuery]`
- **Navegación sin recargas:** `NavLink` con su `active` y `NavigateTo` con la navegación mejorada
- **Maqueta y secciones:** `@Body`, `@layout` excepcional y `SectionOutlet` con `SectionContent`
- **La 404:** `NotFoundPage` para la ruta y el middleware para la dirección tecleada
- 📌 **Ejemplo real:** YouTube: la ruta dice que se abre el reproductor y la query, qué vídeo.

#### Punto 07: servidor, circuitos y SignalR
- **Circuito:** la sesión viva de una pestaña, con sus componentes y su estado
- **Lo que viaja:** eventos que suben y lotes de render que bajan, con latidos en las dos direcciones
- **Desconexiones:** reconexión a tiempo con estado; si se pasa, circuito nuevo y estado fuera
- **Coste:** no se paga al cargar: se paga en memoria por cada circuito abierto
- 📌 **Ejemplo real:** El chat de un directo: la conversación viva sin recargar nunca.

#### Punto 08: WebAssembly y consumo de APIs
- **Arranque:** HTML con splash, descarga del motor y de tus DLL, `Program.cs` en el navegador
- **API desde el componente:** `HttpClient` con sus tres estados: cargando, dato y error traducido
- **Descarga y caché:** direcciones con huella; PWA instalable que arranca sin red los ficheros, no tus datos
- **La lógica que baja, se puede leer con F12:** lo sensible se queda en el servidor
- 📌 **Ejemplo real:** AulaChat, cliente que baja su programa y habla con su servidor con tres segundos de espera.

#### Punto 09: convivencia con páginas y controladores
- **La etiqueta `<component>`:** con `type`, `render-mode` y `param-` para meter piezas en páginas y vistas
- **Cinco modos para el embebido:** `ServerPrerendered` es el de casa
- **Preparación única:** `_Imports.razor`, `HeadOutlet` y script en la maqueta, `AddServerSideBlazor` y `MapBlazorHub`
- **Migrar por partes:** lo nuevo como componente, lo interactivo primero, lo viejo al tocarse
- 📌 **Ejemplo real:** Amazon: página de servidor de toda la vida con un carrusel vivo dentro.

### Parte 3: interfaz viva

#### Punto 10: formularios y validación
- **`EditForm`:** con `DataAnnotationsValidator` y campos `Input*`; solo envía con `OnValidSubmit`
- **Dónde se valida:** donde vive el componente, y en el servidor otra vez antes de guardar con **422**
- **Mensajes y foco:** `ValidationMessage` junto al campo, `ValidationSummary` arriba y `FocusAsync` al error
- **Ficheros:** `InputFile` con su límite en cliente y la validación real en recepción
- **`EditContext`:** `OnFieldChanged` sostiene el estado en vivo mientras se teclea
- 📌 **Ejemplo real:** Amazon guardando una dirección: avisos pegados al campo y envío solo al completo.

#### Punto 11: interoperabilidad con JavaScript
- **`IJSRuntime`:** `InvokeAsync` e `InvokeVoidAsync` de C# a JavaScript
- **La vuelta:** `[JSInvokable]` con `DotNetObjectReference`, liberado en el desmontaje
- **Módulos ES:** importados desde `OnAfterRender` con `primerPintado`
- **Precauciones:** sin interop durante el prerender, llamadas por gesto y `JSException` traducida a aviso
- 📌 **Ejemplo real:** AulaChat y sus funciones de scroll y foco, llamadas desde C#.

#### Punto 12: comunicación multinivel y store
- **Cascada:** `CascadingValue` y `[CascadingParameter]` bajan datos; la profundidad, se paga
- **Store central:** fuente única, lectura por suscripción y escritura por acciones
- **Persistencia:** base de datos para datos; el almacén del huésped, para comodidades
- **La elección:** servicio si no hay estado, cascada si baja, store si hay estado que cambia
- 📌 **Ejemplo real:** La cesta de Amazon: una sola cesta que miran cabecera, producto y checkout.

### Parte 4: terceros, híbrido y seguridad

#### Punto 13: servicios de terceros
- **Mashup:** una pantalla con datos de orígenes distintos que el usuario no descompone
- **Frente al tercero:** tiempo de espera, fallo por fuente y degradación elegante
- **Claves y CORS:** la clave vive en el servidor; el CORS lo autoriza el tercero o pasas por tu API
- **DiceBear y el mapa:** respaldo de iniciales y `redimensionar()` cuando cambia el hueco
- **Cuenta externa:** redirección y canje entre servidores; la contraseña nunca pasa por tu app
- 📌 **Ejemplo real:** AulaChat con sus avatares de DiceBear y sus iniciales de emergencia.

#### Punto 14: aplicaciones híbridas y huéspedes
- **Híbrido:** salir del navegador; la misma biblioteca de componentes en varias casas
- **La RCL:** componentes, stores y estilos compartidos por la ruta `_content/...`
- **Cada huésped:** su arranque, su configuración y sus servicios; nada de eso se comparte
- **Capacidades como interfaz:** la biblioteca pide y el huésped implementa y registra
- 📌 **Ejemplo real:** AulaChat, con su biblioteca montada en el navegador y en su ventana.

#### Punto 15: BlazorWebView en escritorio
- **El control:** `BlazorWebView` pinta componentes sobre WebView2 dentro de la ventana
- **El proyecto:** SDK Razor, TFM con versión de Windows y `AddWpfBlazorWebView()` antes que la ventana
- **El arranque:** proveedor de servicios construido primero y la ventana después
- **Los recursos:** `wwwroot` propio, `_content/...` de la biblioteca y `blazor.webview.js`
- 📌 **Ejemplo real:** La ventana de escritorio de AulaChat, con la misma biblioteca de siempre.

#### Punto 16: autenticación en componentes
- **El estado que baja:** `CascadingAuthenticationState` reparte quién es el usuario
- **`AuthorizeView`:** pinta por usuario, rol o política sin un solo `if` a mano
- **Candado de ruta:** `AuthorizeRouteView` con `@attribute [Authorize]` para quien teclea la dirección
- **Cookie o token:** mismo origen con cookie; cliente separado con `Authorization: Bearer`
- 📌 **Ejemplo real:** Tu banco, que sabe quién eres en todas sus pantallas sin que se lo pases.

### Parte 5: calidad y entrega

#### Punto 17: pruebas y depuración
- **bUnit:** `RenderComponent`, `Find` y sus disparos montan la pieza sin navegador
- **Falsos:** servicios y stores de mentira contra la interfaz, puestos antes de montar
- **Tres frentes:** servidor con depurador, navegador con F12 y escritorio con su salida
- **`ErrorBoundary`:** atrapa su rama, pinta su `ErrorContent` y se recupera con `Recover`
- 📌 **Ejemplo real:** AulaChat con su `StoreFalsa`, pidiendo a sus componentes todo lo que quieren oír.

#### Punto 18: optimización del rendimiento
- **Mide antes:** pintadas de más, listas inmensas y peso de descarga, con número en la mano
- **Virtualización:** la lista pinta solo lo visible y pide datos por trozos
- **Carga diferida:** `BlazorWebAssemblyLazyLoad` con `OnNavigateAsync` y `LazyAssemblyLoader`
- **Poda y AOT:** menos peso contra más tiempo de compilación; se comparan y se dejan si compensan
- **Memoria:** derivado calculado, red caducada y suscripciones con su `Dispose`
- 📌 **Ejemplo real:** Google Sheets, que pinta las celdas del área visible y no el millón.

#### Punto 19: documentación y despliegue
- **Contrato documentado:** `///` en parámetros y avisos, con ejemplo copiable en el catálogo
- **Accesibilidad:** semántica real, etiquetas ligadas, foco con dirección y texto alternativo
- **Publicar por modo:** servidor a ejecutable o contenedor, cliente a sitio estático, escritorio a `.exe`
- **Sobre lo publicado:** se comprueba siempre en la carpeta de `publish`, no en la de desarrollo
- 📌 **Ejemplo real:** La documentación de AulaChat, con su carpeta `docs/` explicando cada pieza.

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

Antes de dar por cerrada la unidad, asegúrate de poder responder **SÍ** a estas preguntas:

### Parte 1: modelos de componentes
- [ ] ¿Distingo una página de un componente y nombro sus tres partes?
- [ ] ¿Nombro los cuatro modos de render y digo dónde corre cada uno?
- [ ] ¿Sigo el ciclo de una petición y sé qué sobrevive a F5 en el modo servidor?
- [ ] ¿Monto un `EditForm` que solo envía con los datos validados?

### Parte 2: navegación y ejecución
- [ ] ¿Doy dirección con `@page` y leo una URL con su ruta, su query y su identificador?
- [ ] ¿Explico por qué el modo servidor manda diferencias y no la página entera?
- [ ] ¿Meto un componente en una página Razor y en una vista de controlador?
- [ ] ¿Protejo una pantalla y sé qué ve alguien que teclea su dirección sin entrar?

### Parte 3: interfaz viva
- [ ] ¿Llamo a JavaScript y vuelvo a C# en las dos direcciones con sus recursos liberados?
- [ ] ¿Explico por qué la interop no funciona durante el prerender?
- [ ] ¿Elijo entre servicio, cascada y store para un estado concreto?
- [ ] ¿Sé qué va a base de datos y qué al almacén del navegador?

### Parte 4: terceros, híbrido y seguridad
- [ ] ¿Integro un tercero con tiempo de espera, fallo por fuente y respaldo?
- [ ] ¿Mantengo las claves fuera del cliente y respeto CORS y límites?
- [ ] ¿Reparto componentes entre biblioteca y huéspedes sin preguntas de plataforma?
- [ ] ¿Monto un `BlazorWebView` que arranca con su proveedor antes que la ventana?

### Parte 5: calidad y entrega
- [ ] ¿Pruebo componentes con bUnit y pongo servicios falsos por delante?
- [ ] ¿Depuro en los tres frentes: servidor, navegador y escritorio?
- [ ] ¿Mido antes de optimizar: cuento nodos, pintadas y peso?
- [ ] ¿Publico los tres modos y sé qué necesita el equipo destino de cada uno?

> 🔧 **Truco:** la mejor forma de aprender es practicando: no leas solo los apuntes, abre el IDE, monta el proyecto del punto y pásate la comprobación con `curl` o con F12 hasta que la respuesta sea la que esperabas.

## 20.6. Glosario de términos

| Término | Definición |
|---------|------------|
| **Componente** | Pieza de interfaz con plantilla, estado y comportamiento en un `.razor` |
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
