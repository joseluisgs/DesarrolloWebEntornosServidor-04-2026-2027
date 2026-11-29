**Test: aplicaciones web híbridas y componentes de servidor en .NET**

**Instrucciones:** Lee cada pregunta cuidadosamente y selecciona la opción que consideres correcta.

---

## PARTE 1 (puntos 00-10)

**Punto 00: Plantillas y comandos de Blazor**

1.  ¿Qué comando crea una aplicación Blazor Web App con interactividad de servidor por defecto?
    A) `dotnet new blazorwasm -n MiApp`
    B) `dotnet new blazor -n MiApp`
    C) `dotnet new mvc -n MiApp`
    D) `dotnet new web -n MiApp`

2.  Quieres crear un cliente WebAssembly instalable y capaz de arrancar sin conexión. ¿Qué opción de plantilla usas?
    A) `--pwa`
    B) `--empty`
    C) `-au Individual`
    D) `--use-program-main`

3.  ¿Dónde escribe LibMan el manifiesto con las librerías del cliente?
    A) En `package.json`
    B) En `libman.json`, en la raíz del proyecto
    C) En `appsettings.json`
    D) En `_Imports.razor`

4.  ¿Qué comando ejecuta solo los tests de un proyecto concreto?
    A) `dotnet test`
    B) `dotnet build`
    C) `dotnet test Proyecto.Test/Proyecto.Test.csproj`
    D) `dotnet run --project Proyecto.Test`

**Punto 01: Arquitectura de componentes**

5.  ¿Cuál es la diferencia fundamental entre una página de siempre y un componente?
    A) La página solo puede tener HTML y el componente, C#
    B) El componente guarda estado y vive más allá de una petición; la página se limita a pintar
    C) La página corre en el navegador y el componente, en el servidor
    D) El componente no puede tener eventos

6.  En el modo servidor, ¿qué es lo que baja al navegador tras un clic?
    A) El programa completo compilado
    B) La página HTML entera, otra vez
    C) Solo la diferencia de marcado que ha cambiado
    D) El código fuente de los componentes

7.  En la redirección de ejecución, ¿qué devuelve el servidor cuando la lógica corre en el cliente?
    A) Nada: en ese modo no hay servidor
    B) Un documento terminado y cierra la petición
    C) Lo necesario para que la lógica siga viva en el navegador, además del HTML inicial
    D) Una lista de rutas en JSON

8.  ¿En qué orden ocurren las fases del ciclo de una petición de componente?
    A) Renderizado, recibido, vuelta a pintar, enviado
    B) Recibido, renderizado, enviado y vuelta a pintar
    C) Enviado, recibido, renderizado, repintado
    D) Recibido, enviado, renderizado, repintado

9.  ¿Quién paga la carga en el modo cliente WebAssembly?
    A) El servidor, al recibir más peticiones
    B) El navegador, en la primera visita, con la descarga del programa
    C) Nadie: la descarga es siempre cero
    D) El proveedor del alojamiento, en la factura

**Punto 02: El modelo unificado**

10. ¿Cuál de estos NO es un modo de render de la Blazor Web App?
    A) Static SSR
    B) Interactive Server
    C) Interactive WebAssembly
    D) Interactive Client-Side Razor

11. ¿Qué hace el modo `InteractiveAuto`?
    A) Decide en el servidor qué modo usa cada usuario
    B) Empieza en el servidor mientras se descarga el cliente y después sigue en WebAssembly
    C) Ejecuta a la vez en las dos casas y elige la respuesta más rápida
    D) Es el modo estático con más caché

12. Con el prerender activado, ¿qué ocurre antes de que el cliente termine de descargar?
    A) Nada: se ve la pantalla de carga hasta el final
    B) El servidor pinta la página con contenido real
    C) El navegador descarga el programa dos veces
    D) Se desactivan los eventos de la página

13. ¿Dónde se declara el modo de render de una pantalla?
    A) En `appsettings.json`, en la sección Blazor
    B) En `Program.cs`, con `AddRenderMode`
    C) Con la etiqueta `@rendermode` en la página o en el uso de un componente
    D) En `_Imports.razor`, con `@mode`

14. ¿Qué elemento del Router ya NO sirve en .NET 10 para la página de no encontrado?
    A) `NotFoundPage`
    B) El render fragment `<NotFound>...</NotFound>`
    C) `NavigationManager.NotFound()`
    D) `UseStatusCodePagesWithReExecute`

**Punto 03: Anatomía de un componente**

15. ¿Dónde vive el estado de un componente?
    A) En los campos del bloque `@code`, en la instancia de la pieza
    B) En `localStorage`, siempre
    C) En el HTML, en los atributos `data-`
    D) En el servidor, en la tabla de sesiones

16. ¿Qué método se ejecuta una sola vez cuando el componente se crea?
    A) `OnParametersSet`
    B) `OnAfterRender`
    C) `OnInitialized` o `OnInitializedAsync`
    D) `Dispose`

17. ¿Dónde es seguro trabajar con el DOM o llamar a JavaScript por primera vez?
    A) En el constructor del componente
    B) En `OnInitialized`
    C) En `OnAfterRender` comprobando `firstRender`
    D) En `Dispose`

18. Si en un mismo manejador cambias tres campos del estado, ¿cuántas veces pinta la pieza?
    A) Tres, una por campo
    B) Una, al terminar el manejador, en lote
    C) Ninguna: hay que llamar a `StateHasChanged` tres veces
    D) Las que decida el navegador

19. ¿Cuál es la causa clásica de un bucle de pintadas sin parar?
    A) Cambiar estado dentro de `OnAfterRender`
    B) Usar `@foreach` con muchas filas
    C) Declarar un campo `private`
    D) Poner `@page` en la pantalla

**Punto 04: Componentes reutilizables**

20. ¿Qué atributo convierte una propiedad pública en un dato que puede mandar el padre?
    A) `[CascadingParameter]`
    B) `[Parameter]`
    C) `[Inject]`
    D) `[JSInvokable]`

21. ¿Cómo sube un componente un aviso a su padre?
    A) Con un `EventCallback` que el padre rellena con su método
    B) Llamando a `NavigationManager.NavigateTo`
    C) Escribiendo en la store del padre
    D) Con `@bind`, que siempre sube

22. ¿Qué permite que un componente pinte contenido escrito por quien lo monta?
    A) El atributo `ChildContent` de tipo `RenderFragment`
    B) La directiva `@body`
    C) El parámetro `[Parameter]` de tipo string
    D) La plantilla `.razor.css`

23. ¿Para qué sirve `@key` en una lista de componentes?
    A) Para dar acceso con teclado a la fila
    B) Para identificar cada elemento y que su estado no se quede en la fila equivocada al cambiar la lista
    C) Para ordenar la lista alfabéticamente
    D) Para guardar la clave en caché

24. ¿Dónde van los estilos aislados de una pieza?
    A) En `wwwroot/app.css`, la hoja global
    B) En un fichero `.razor.css` junto a su plantilla, con alcance propio
    C) En el atributo `style` de la etiqueta raíz
    D) En `Program.cs`, registrándolos

**Punto 05: Enlazado de datos y eventos**

25. ¿Qué hace `@bind="valor"` en un campo?
    A) Solo escribe el dato en la vista
    B) Escribe el valor actual y actualiza el dato cuando el navegador dispara el evento de cambio
    C) Lo actualiza en cada tecla, siempre
    D) Enlaza el campo con la base de datos

26. ¿Cómo consigues que el dato se actualice con cada tecla?
    A) Con `@bind:event="oninput"`
    B) Con `@onchange`
    C) Con `@bind:after`
    D) Con `@onkeydown:preventDefault`

27. ¿Qué argumento recibe el manejador de `@onkeydown`?
    A) `MouseEventArgs`
    B) `ChangeEventArgs`
    C) `KeyboardEventArgs`
    D) `FocusEventArgs`

28. ¿Cuál es la forma segura de quitar un elemento de una lista que se está viendo?
    A) Por su índice, con `RemoveAt`
    B) Por su referencia, con `Remove`, para no coger la fila equivocada si la lista cambió
    C) Borrando el nodo del DOM con JavaScript
    D) Recargando la pantalla

29. ¿Cuándo se evalúa una expresión `@` escrita en la plantilla?
    A) Solo al compilar el componente
    B) En cada pintada, con los datos actuales
    C) Únicamente la primera vez
    D) Cuando el navegador lo pide con F12

**Punto 06: Enrutamiento, maquetas y navegación**

30. ¿Qué convierte un componente en una dirección que se puede pedir en la barra?
    A) La directiva `@page`
    B) El atributo `[Route]` en `Program.cs`
    C) La etiqueta `<a href>`
    D) El nombre del fichero `.razor`

31. Con una ruta `/productos/{Id:long}`, ¿qué pasa si alguien teclea `/productos/abc`?
    A) Abre la pantalla con `Id = 0`
    B) No case con ninguna ruta y se muestra la página de no encontrado
    C) Abre la pantalla con `Id = "abc"`
    D) Devuelve un error de compilación

32. ¿Qué hace `NavLinkMatch.All` en un `NavLink`?
    A) Activa el enlace con cualquier prefijo de la URL
    B) Activa el enlace solo cuando la URL coincide entera (ignorando query y fragmento)
    C) Hace que el enlace recargue la página
    D) Pinta todos los enlaces como activos

33. ¿Con qué atributo recibe una pantalla el valor de la query `?q=teclado`?
    A) `[Parameter]`
    B) `[SupplyParameterFromQuery]`
    C) `[SupplyParameterFromForm]`
    D) `[CascadingParameter]`

34. Si alguien teclea en la barra una dirección que no existe, ¿quién manda en la aplicación?
    A) El middleware de códigos de estado con su `NotFoundPage`, junto al enrutador
    B) Solo el Layout
    C) El proveedor de datos
    D) Nadie: se queda la pantalla en blanco

**Punto 07: Servidor, circuitos y SignalR**

35. ¿Qué es un circuito en el modo servidor?
    A) Una petición HTTP más
    B) La sesión viva de una pestaña, con sus componentes y su estado
    C) El cable de red entre navegador y servidor
    D) Un pool de hilos del servidor

36. ¿Qué ocurre con el estado de los componentes al pulsar F5?
    A) Se guarda en la base de datos
    B) Sobrevive, porque el circuito se reconecta
    C) Se pierde: F5 es un circuito nuevo
    D) Se copia al `localStorage` automáticamente

37. En el modo servidor, ¿qué sube por la conexión?
    A) Los datos completos de la base de datos
    B) Eventos de interfaz y latidos
    C) Las DLL de la aplicación
    D) Las imágenes de la página

38. ¿Qué baja por la conexión SignalR del modo servidor?
    A) El código fuente de los componentes
    B) Lotes de render con la diferencia de marcado y avisos del marco
    C) La página HTML entera en cada clic
    D) El manifiesto de paquetes

39. ¿Cómo se llama al componente que la plantilla muestra mientras se reconecta?
    A) `ErrorBoundary`
    B) `ReconnectModal`
    C) `LoadingScreen`
    D) `CircuitBreaker`

**Punto 08: WebAssembly y consumo de APIs**

40. ¿Dónde se ejecuta el `Program.cs` de un cliente WebAssembly?
    A) En el servidor, al publicar
    B) En el navegador, dentro de WebAssembly
    C) En el servicio de ficheros estáticos
    D) En el cargador de Windows

41. ¿Qué muestra la página mientras se descarga el programa en un cliente puro?
    A) Nada: la pestaña queda vacía
    B) El splash de carga del `index.html` y, al fallar, el aviso de `#blazor-error-ui`
    C) Un vídeo de bienvenida
    D) El último HTML cacheado

42. Tu `HttpClient` lanza `HttpRequestException` porque la API no contesta. ¿Qué haces?
    A) Dejar la excepción subir para que el navegador la pinte
    B) Cogerla y pintar un aviso entendible con la interfaz en su estado de error
    C) Reintentar en bucle hasta que conteste
    D) Esconder el componente

43. ¿Para qué sirve la huella (`fingerprint`) en las direcciones de los ficheros del marco?
    A) Para identificar al usuario
    B) Para que, si la versión cambia, cambie la dirección y el navegador baje lo nuevo; si no, se quede en caché
    C) Para comprimir los ficheros
    D) Para firmar las peticiones HTTPS

44. ¿Por qué el modo sin conexión de la PWA no se prueba sobre `dotnet watch`?
    A) Porque en desarrollo el trabajador de servicio no cachea nada, a propósito
    B) Porque en desarrollo no hay trabajador de servicio
    C) Porque el modo avión solo funciona en producción
    D) Porque `dotnet watch` desactiva el manifiesto

**Punto 09: Convivencia con páginas y controladores**

45. ¿Qué etiqueta embebe un componente en una página Razor o en una vista MVC?
    A) `<component>` con `type` y `render-mode`
    B) `<blazor>`
    C) `<partial>`
    D) `<render>`

46. ¿Qué `render-mode` pinta el componente con la página y además deja el marcador para hacerlo interactivo?
    A) `Static`
    B) `Server`
    C) `ServerPrerendered`
    D) `None`

47. ¿Cómo le pasas un dato desde la página al componente embebido?
    A) Con el prefijo `param-` y el nombre de su propiedad
    B) Con `asp-for`
    C) Con `ViewData`
    D) Con `@inject`

48. ¿Dónde va `MapBlazorHub()` en un proyecto existente?
    A) Antes de `MapRazorPages`
    B) Después de los rutas de las páginas y los controladores
    C) Dentro del `appsettings.json`
    D) En el `_ViewImports.cshtml`

49. En la convivencia, ¿qué vale y qué no a la inversa?
    A) La página puede usar componentes; el componente no puede usar parciales ni secciones de la vista
    B) El componente puede usar parciales; la página no puede usar componentes
    C) Las dos cosas funcionan en las dos direcciones
    D) Ninguna de las dos funciona sin JavaScript

**Punto 10: Formularios y validación**

50. ¿Qué hace que un `EditForm` solo ejecute el guardado cuando todo valida?
    A) El evento `OnSubmit`
    B) El evento `OnValidSubmit`
    C) El atributo `[Required]`
    D) El `ValidationSummary`

51. ¿Dónde corre la validación de atributos de un componente?
    A) Solo en el navegador, siempre
    B) Donde viva el componente, y en el servidor se vuelve a comprobar antes de guardar
    C) Solo en la base de datos
    D) En el Tag Helper de la página

52. Si tu API recibe un dato que incumple sus reglas de validación, ¿qué código responde según el criterio del curso?
    A) **200** con un mensaje en el cuerpo
    B) **404**
    C) **422** con los detalles del fallo
    D) **500**

53. ¿Qué componente pone el aviso justo debajo de su campo?
    A) `ValidationSummary`
    B) `ValidationMessage`
    C) `ValidationProvider`
    D) `InputError`

54. ¿Qué pieza del formulario se entera de cada cambio de campo mientras el usuario escribe?
    A) El `EditContext` y su evento `OnFieldChanged`
    B) El `DataAnnotationsValidator`
    C) El `ModelBinder`
    D) El antiforgery token

---

## PARTE 2 (puntos 11-20)

**Punto 11: Interoperabilidad con JavaScript**

55. ¿Qué servicio usas para llamar a una función del navegador desde C#?
    A) `IHttpClientFactory`
    B) `IJSRuntime`, con `InvokeAsync` o `InvokeVoidAsync`
    C) `INavigationManager`
    D) `IDotNetHub`

56. ¿Qué necesitas para que JavaScript llame a un método de tu componente?
    A) Un `EventCallback` y una dirección de correo
    B) El método marcado con `[JSInvokable]` y una referencia `DotNetObjectReference`
    C) Un atributo `[Route]`
    D) El `EditContext`

57. ¿Cómo importas un módulo ES desde un componente?
    A) Con una etiqueta `<script type="module">` en la plantilla
    B) Con `await using var modulo = await JS.InvokeAsync<IJSObjectReference>("import", "./js/modulo.js")`
    C) Con `npm import` en `Program.cs`
    D) Con la directiva `@module`

58. ¿Qué ocurre si llamas a JavaScript durante el prerender?
    A) Funciona igual, porque el marco lo emula
    B) No hay navegador: la llamada revienta, y por eso va en `OnAfterRender` con `primerPintado`
    C) Se pospone hasta el siguiente clic
    D) Devuelve `null` sin error

59. ¿Qué se debe hacer con un `DotNetObjectReference` cuando la pieza se desmonta?
    A) Nada, el recolector de basura lo gestiona
    B) Guardarlo en un campo estático para reutilizarlo
    C) Liberarlo en `DisposeAsync`
    D) Pasarlo al siguiente componente

**Punto 12: Comunicación multinivel y store**

60. ¿Qué hacen `CascadingValue` y `[CascadingParameter]`?
    A) Bajan un valor por toda la rama sin que los componentes intermedios lo pasen a mano
    B) Conectan dos componentes hermanos directamente
    C) Guardan el estado en disco
    D) Validan parámetros entre piezas

61. ¿Qué aportas al `CascadingValue` para ahorrar pintadas cuando el valor no cambia?
    A) `IsFixed="true"`
    B) `IsStatic="true"`
    C) `Cache="true"`
    D) `@key="fijo"`

62. En una store central, ¿cómo se modifica el estado?
    A) Desde cualquier manejador que lo necesite
    B) Solo mediante acciones que la store procesa
    C) Directamente desde la plantilla con `@bind`
    D) Escribiendo en la base de datos

63. ¿Dónde guardas el filtro para que sobreviva a una recarga en el navegador?
    A) En el circuito del servidor
    B) En `localStorage`, con el puente del punto 11
    C) En un campo estático de la store
    D) En la URL, siempre

64. ¿Cuándo toca una store y no un servicio inyectado?
    A) Cuando no hay estado que notificar
    B) Cuando hay estado que muchas piezas leen y que cambia notificando a los suscritos
    C) Cuando el dato solo baja de lo alto a lo bajo
    D) Cuando no hay red

**Punto 13: Servicios de terceros**

65. ¿Qué es un mashup?
    A) Una página que mezcla dos hojas de estilos
    B) Una pantalla compuesta con datos de orígenes distintos que el usuario no descompone
    C) Un archivo comprimido de imágenes
    D) Una técnica de compilación

66. ¿Dónde debe vivir la clave secreta de un servicio de terceros?
    A) En el código, comentada
    B) En el repositorio, en un fichero de configuración
    C) En el cliente o en `user-secrets` en desarrollo; para lo sensible, en el servidor
    D) En el nombre del dominio

67. Si tu navegador llama a una API de otro dominio y esa API no manda cabeceras CORS, ¿qué ocurre?
    A) Nada, CORS es solo para servidores antiguos
    B) El navegador corta la petición aunque el servicio esté perfecto
    C) Se convierte en una petición del servidor automáticamente
    D) Responde **401**

68. ¿Qué haces cuando un tercero tarda más de lo que aguanta tu pantalla?
    A) Esperas, aunque sea un minuto
    B) Tiempo de espera puesto a propósito y estado de error traducido al usuario
    C) Recargas la página en bucle
    D) Quitas el aviso de carga

69. Al cambiar el tamaño del hueco de un mapa montado con librería, ¿qué debes avisarle?
    A) Nada, se redimensiona solo
    B) Que recalcule su tamaño con `invalidateSize()`
    C) Que se destruya y se cree de nuevo
    D) Que cambie de proveedor de mosaicos

**Punto 14: Aplicaciones híbridas y huéspedes**

70. ¿Qué significa que una aplicación es híbrida en esta unidad?
    A) Que mezcla JavaScript y C# en la misma función
    B) Que la misma biblioteca de componentes corre en un huésped que no es navegador
    C) Que usa WebAssembly y servidor a la vez en todas las pantallas
    D) Que está hecha con dos frameworks de CSS

71. ¿Por qué camino sirve el huésped los estilos y scripts de la biblioteca compartida?
    A) Por la ruta `_content/NombreDeLaBiblioteca/...`
    B) Por la ruta `/node_modules/...`
    C) Los copia al `wwwroot` en cada compilación
    D) Desde un CDN público obligatorio

72. ¿Dónde vive la configuración de cada huésped?
    A) En la biblioteca compartida, para que sea la misma
    B) En el fichero de configuración de su propio contenedor
    C) En el navegador, en una cookie
    D) Compilada en el ensamblado de la biblioteca

73. ¿Qué patrón permite que la misma store funcione en navegador y en escritorio?
    A) Que la store lea directamente el `localStorage` en ambos
    B) Que la biblioteca pida una capacidad por interfaz y cada huésped registre su implementación
    C) Que la store consulte la plataforma con `#if`
    D) Que la store se duplique en cada huésped

**Punto 15: BlazorWebView en escritorio**

74. ¿Qué control pinta componentes Razor dentro de una ventana de Windows?
    A) El `WebBrowser` de WPF
    B) El `BlazorWebView`, sobre WebView2
    C) Un `iframe` de HTML
    D) El `RenderTransform`

75. ¿Qué SDK necesita el proyecto WPF para que funcionen sus ficheros estáticos?
    A) `Microsoft.NET.Sdk.Web`
    B) `Microsoft.NET.Sdk.Razor`
    C) `Microsoft.NET.Sdk.Worker`
    D) `Microsoft.NET.Sdk.BlazorWebAssembly`

76. ¿Qué `TargetFramework` necesita el proyecto de escritorio con BlazorWebView?
    A) `net10.0`
    B) `net10.0-windows`
    C) `net10.0-windows10.0.19041.0`
    D) `net10.0-browser`

77. ¿Qué script arranca Blazor en el `index.html` del huésped de escritorio?
    A) `blazor.web.js`
    B) `blazor.server.js`
    C) `blazor.webview.js`
    D) `blazor.webassembly.js`

**Punto 16: Autenticación en componentes**

78. ¿Cómo llega el estado de identificación hasta cualquier componente?
    A) Pasándolo a mano de componente en componente
    B) Envuelto en `CascadingAuthenticationState`, que lo reparte en cascada
    C) Con una variable global en JavaScript
    D) Con un `@bind` desde la página

79. ¿Qué componente pinta distinto según el usuario, el rol o la política sin escribir `if`?
    A) `AuthorizeView`
    B) `ValidationView`
    C) `CascadeView`
    D) `Router`

80. ¿Qué combinación protege una pantalla para quien teclea la dirección a mano?
    A) Ocultar el enlace del menú
    B) `AuthorizeRouteView` en el enrutador y `@attribute [Authorize]` en la pantalla
    C) Un campo oculto con el rol
    D) `Match="NavLinkMatch.All"`

81. Un botón que solo se pinta para administradores, ¿protege esa zona?
    A) Sí, porque no se ve
    B) No: la interfaz adorna; el candado es de la ruta y del servidor
    C) Sí, si además lleva `@key`
    D) Solo en modo servidor

82. ¿Qué viaja en la cabecera cuando el cliente con API separada usa token?
    A) `Authorization: Bearer ...`
    B) `Cookie: .AspNetCore.Session`
    C) `X-Role: usuario`
    D) `Referer: localhost`

**Punto 17: Pruebas y depuración**

83. ¿Qué motor monta un componente en memoria para probarlo sin navegador?
    A) NUnit
    B) bUnit
    C) Moq
    D) FluentAssertions

84. ¿Cómo disparas un clic dentro de un test con bUnit?
    A) `cut.InvokeAsync("click")`
    B) `cut.Find("button").Click()`
    C) `cut.Render().Press()`
    D) `JSInterop.Invoke("click")`

85. ¿Cuándo se registran los servicios falsos del componente?
    A) Después de renderizar, para sustituirlos
    B) Antes de montar el componente, en `Services` del contexto de pruebas
    C) En `Program.cs` del proyecto de pruebas, solo en Release
    D) Con un `MockRepository` en tiempo de ejecución

86. ¿Qué hace un `ErrorBoundary`?
    A) Reintenta la petición de red en bucle
    B) Atrapa el error de su rama, pinta su `ErrorContent` y se recupera con `Recover`
    C) Rompe la aplicación para que se vea el error
    D) Oculta la excepción en la consola

87. En el huésped de escritorio, ¿cómo depuras un fallo de la lógica?
    A) Con F12 y su pestaña Sources
    B) Con el depurador de .NET y la salida del proceso: no hay F12
    C) Con `console.log`
    D) No se puede depurar

**Punto 18: Optimización del rendimiento**

88. ¿Qué componente pinta solo lo que cabe en pantalla en una lista larga?
    A) `Virtualize`
    B) `DataGrid`
    C) `Repeat`
    D) `VirtualList`

89. ¿Cómo marcas un ensamblado para bajarlo diferidamente en un cliente WebAssembly?
    A) Con `<BlazorWebAssemblyLazyLoad Include="MiModulo.wasm" />` en el `.csproj`
    B) Con `lazy="true"` en el `@page`
    C) Con `dotnet new lazyload`
    D) Con `@rendermode Lazy`

90. ¿Qué componente o servicio decide cuándo cargar esos ensamblados?
    A) El `EditForm` al enviar
    B) El `Router` con su `OnNavigateAsync` y el `LazyAssemblyLoader`
    C) El `HttpClient` al detectar la ruta
    D) El trabajador de servicio de la PWA

91. ¿Qué interruptor permite frenar los repintados de una pieza que recibe ráfagas?
    A) `ShouldRender`
    B) `StopRender`
    C) `@render="pausa"`
    D) `IsFixed`

**Punto 19: Documentación y despliegue**

92. ¿Con qué se documenta el parámetro de un componente?
    A) Con `/// <param>` sobre la propiedad, sin silenciar CS1591
    B) Con un comentario `@*` en la plantilla
    C) Con un fichero `docs.txt` aparte
    D) Con el nombre del parámetro, solo

93. ¿Cuál es la forma accesible de montar un botón?
    A) `<div class="boton" @onclick="...">`
    B) `<button @onclick="...">`
    C) `<span onclick="...">`
    D) `<a href="#">Guardar</a>` sin destino

94. ¿Qué produce `dotnet publish -c Release` de un cliente WebAssembly?
    A) Un ejecutable de Windows
    B) Un sitio estático: HTML, JavaScript, estilos y ensamblados
    C) Una imagen de Docker, automáticamente
    D) Un paquete NuGet

95. ¿Qué orden usas para publicar el huésped WPF?
    A) `dotnet publish -c Release -r win-x64`
    B) `dotnet publish -c Release -o publish --pwa`
    C) `dotnet pack -c Release`
    D) `dotnet new wpf --publish`

**Punto 20: Resumen y conclusiones**

96. Según el resumen, ¿cuántos modos de render recorre la unidad?
    A) Dos: estático e interactivo
    B) Tres: servidor, cliente y auto
    C) Cuatro: Static SSR, Interactive Server, Interactive WebAssembly e Interactive Auto
    D) Cinco, incluido el modo híbrido

97. Según el resumen, ¿qué mecanismo eliges para un estado que cambia y que miran muchas piezas sin parentesco?
    A) Un servicio inyectado simple
    B) Un valor en cascada profundo
    C) Una store central
    D) Una cookie

98. En el mapa de conexiones de la unidad, ¿qué se lleva de aquí a la UD05?
    A) Los componentes y la interacción en la web, con otro stack
    B) Los formularios Razor Pages, tal cual
    C) El modelo unificado de Blazor para JVM
    D) La caché de salida de la unidad anterior

99. ¿En cuántas partes agrupa el resumen los veinte puntos de la unidad?
    A) En dos
    B) En tres
    C) En cuatro
    D) En cinco

100. ¿Qué dice la regla de oro del resumen sobre optimizar?
    A) Optimiza primero y mide después: el usuario nota el cambio
    B) Mide antes de optimizar: sin número, no hay optimización
    C) Optimiza solo el CSS, que es lo que se ve
    D) No optimices nunca: el motor lo hace solo
