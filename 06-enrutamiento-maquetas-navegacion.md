- [6. Enrutamiento, maquetas y navegación](#6-enrutamiento-maquetas-y-navegación)
  - [6.1. Páginas con ruta: la directiva de página](#61-páginas-con-ruta-la-directiva-de-página)
  - [6.2. El enrutador y las rutas con parámetros](#62-el-enrutador-y-las-rutas-con-parámetros)
  - [6.3. Menús y navegación sin recargar](#63-menús-y-navegación-sin-recargar)
  - [6.4. Maquetas de página: la carcasa y sus secciones](#64-maquetas-de-página-la-carcasa-y-sus-secciones)
  - [6.5. Consultas en la URL y página no encontrada](#65-consultas-en-la-url-y-página-no-encontrada)
    - [La 404 tiene dos puertas](#la-404-tiene-dos-puertas)
  - [6.6. Buenas prácticas](#66-buenas-prácticas)
  - [6.7. Reto: da direcciones a tu cliente de Funkos](#67-reto-da-direcciones-a-tu-cliente-de-funkos)
    - [6.7.1. Contexto](#671-contexto)
    - [6.7.2. Mapa de rutas](#672-mapa-de-rutas)
    - [6.7.3. Retos](#673-retos)



# 6. Enrutamiento, maquetas y navegación

> 💡 **Punto de partida:** Abres un enlace de Amazon que te han mandado por WhatsApp: `amazon.es/dp/B0...`. Si cambias las letras de ese código, llegas a otro producto; si borras la dirección, a la portada. Esa dirección no es un archivo que exista en el servidor: es una pregunta que alguien tiene que responder en caliente: ¿qué pantalla se pinta aquí? En este punto el componente se convierte en página con ruta, y ves quién contesta a esa pregunta, cómo se navega sin recargar y qué pasa cuando la dirección no corresponde a nada.

En este punto aprenderás a dar dirección a un componente con `@page`, a seguir el recorrido de una URL hasta su pantalla con parámetros y restricciones, a moverte sin recargar con `NavLink` y `NavigationManager`, a compartir una maqueta entre pantallas, y a recibir la query y servir la 404.

**Objetivos de aprendizaje:**

- Convertir un componente en pantalla con ruta, y dar varias rutas a la misma pantalla
- Seguir el recorrido de una URL por el enrutador hasta su componente, con parámetros y restricciones
- Navegar sin recargar con `NavLink` y `NavigationManager.NavigateTo`
- Compartir maqueta con `@layout` y rellenar sus huecos con secciones
- Recibir la query con `[SupplyParameterFromQuery]` y servir la página de no encontrado

> 📝 **Nota:** seguimos con ProductosApp: las rutas de este punto son las de su catálogo y la maqueta que compartes es la de toda la aplicación.

## 6.1. Páginas con ruta: la directiva de página

Un componente cualquiera solo se monta desde otro componente. Para que se pueda pedir en la barra de direcciones hace falta una etiqueta: `@page`, con la dirección escrita encima. Al compilar, Blazor le añade al componente el atributo de ruta, y al arrancar el enrutador escanea el ensamblado buscando todos los que lo traigan.

```razor
@* Pages/Productos.razor: con @page, la pieza se convierte en dirección *@
@page "/productos"

<h1>Productos del catálogo</h1>

@code {
    // A partir de aquí, /productos abre esta pantalla
}
```

La misma pantalla puede tener varias puertas: basta con repetir la directiva. Es lo que hace una portada que también responde en `/home`.

```razor
@* Una pantalla, dos direcciones *@
@page "/productos"
@page "/catalogo"
```

Y si vienes de la unidad anterior, esto ya te suena: el `@page` de Razor Pages y el de Blazor son la misma etiqueta con destinos distintos.

| | Razor Pages (unidad anterior) | Blazor |
|---|---|---|
| **Fija** | La dirección de un `.cshtml` | La dirección de un `.razor` con `@page` |
| **Detrás hay** | Un `PageModel` con sus manejadores | El propio componente |
| **Variar la dirección** | Se pone otra página | Se repite `@page` en el mismo fichero |
| **Sin la directiva** | La página no se puede pedir | El componente solo se monta desde otro |

📌 **Ejemplo real:** Spotify. La ficha de un artista vive en `open.spotify.com/artist/6XyH8...`: la dirección lleva dentro el identificador, y si le cambias las letras llegas a otro artista. Eso es una ruta con parámetro, que es lo del apartado siguiente.

> ⚠️ **Advertencia:** un componente sin `@page` no se puede pedir en la barra de direcciones: la respuesta es 404. Si tu pantalla no abre escribiendo la URL, lo primero que miras es si tiene la directiva; es el mismo tropiezo que ya diste con las páginas Razor.

> 💡 **Consejo:** escribe las rutas en minúscula y sin acentos ni espacios: `/productos/nuevo`. Las URLs se copian, se pegan y se mandan por correo, y todo lo que no es llano se complica en el camino.

## 6.2. El enrutador y las rutas con parámetros

Quien contesta a la pregunta de la dirección es el componente `Router`, que vive en `Routes.razor` dentro de la carcasa de la aplicación. Este es, literalmente, el que trae la plantilla de .NET 11:

```razor
@* Components/Routes.razor, tal y como lo trae la plantilla *@
<Router AppAssembly="typeof(Program).Assembly" NotFoundPage="typeof(Pages.NotFound)">
    <Found Context="routeData">
        <RouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)" />
        <FocusOnNavigate RouteData="routeData" Selector="h1" />
    </Found>
</Router>
```

El recorrido es siempre el mismo: el `Router` mira la URL, encuentra la pantalla que case, le pasa sus parámetros y se la entrega al `RouteView`, que la pinta dentro de su maqueta. Si nada case, manda a la página de no encontrado.

```mermaid
graph TD
    A["El navegador pide<br/>/productos/7"] --> B["El Router lee la URL"]
    B --> C{"¿Hay ruta<br/>que case?"}
    C -->|"Sí"| D["Crea el componente<br/>y le pasa {Id:long}"]
    C -->|"No"| E["NotFoundPage:<br/>la página NotFound.razor"]
    D --> F["RouteView la pinta<br/>en su maqueta"]
    E --> F

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#2196F3,color:#fff
```

Cuando la dirección lleva un trozo de dato, ese trozo se declara en la ruta y llega al componente como un parámetro normal. Y si la ruta exige que ese trozo sea un número, se le pone una restricción: ¿y si la URL trae letras donde la ruta espera números? Pues no case, y esa pantalla no se abre.

```razor
@* Ruta con parámetro y restricción *@
@page "/productos/{Id:long}"

<h1>Producto @Id</h1>

@code {
    [Parameter]
    public long Id { get; set; }
}
```

El nombre del segmento (`Id`) corresponde con el nombre de la propiedad, y esa correspondencia no distingue mayúsculas: en la ruta puede venir `id` y la propiedad seguir siendo `Id`. Las restricciones más usadas son estas:

| Restricción | Ejemplo de ruta | Casa con |
|---|---|---|
| `int` / `long` | `/productos/{Id:long}` | Números enteros |
| `decimal` | `/ofertas/{Precio:decimal}` | Números con decimales |
| `bool` | `/listado/{SoloActivos:bool}` | `true` o `false` |
| `guid` | `/pedidos/{Codigo:guid}` | Identificadores GUID |
| `?` opcional | `/productos/{Id?}` | Ruta con o sin ese trozo |
| `*` atrapador | `/docs/{*Ruta}` | Varias carpetas de una vez |

> 📝 **Nota:** las restricciones de tipo convierten la URL con cultura invariante: `/ofertas/49.99` funciona igual en un equipo con coma decimal o con punto, porque la URL no se traduce. Y si alguna vez declaras una ruta opcional que atrape todo (`/{algo?}`), el navegador puede acabar pidiendo tu CSS como si fuera una ruta: la restricción `:nonfile` lo evita.

📌 **Ejemplo real:** Netflix. Cada ficha de película vive en `netflix.com/title/123457`: la ruta es siempre la misma y el número de dentro decide qué portada se carga.

> 💡 **Analogía:** el enrutador es el conserje del edificio: no se sabe de memoria el piso de nadie, mira la dirección que traes, te abre la puerta que corresponde y, si esa dirección no está en su lista, te manda con el de guardia, que es la página de no encontrado.

> ⚠️ **Advertencia:** el parámetro de ruta necesita `[Parameter]`. Si te olvidas del atributo, la propiedad se queda en su valor por defecto y la pantalla pinta un hueco sin dar ningún error: la ruta case, pero el dato no llega.

## 6.3. Menús y navegación sin recargar

Hay dos formas de resolver una URL, y conviene distinguirlas. Cuando la pantalla es estática, el enrutador del servidor resuelve con la ruta de la petición HTTP; cuando la pantalla es interactiva, el enrutador vive en el cliente, mira la dirección del navegador y cambia de pantalla **sin pedir un documento nuevo**. Además, en las Blazor Web App la navegación entre páginas está mejorada: en vez de recargar el documento, se pide solo el contenido con un `fetch` y se parchea en la página, conservando hasta la posición de desplazamiento.

El menú se hace con `NavLink`, que es un enlace normal que además enciende su clase `active` cuando la URL le corresponde:

```razor
@* Components/Layout/NavMenu.razor, extracto *@
<div class="nav-item">
    <NavLink class="nav-link" href="" Match="NavLinkMatch.All">Inicio</NavLink>
</div>
<div class="nav-item">
    <NavLink class="nav-link" href="productos">Productos</NavLink>
</div>
```

`NavLinkMatch.All` exige que la URL coincida entera (el Inicio solo está activo en `/`), mientras que el modo por defecto, `NavLinkMatch.Prefix`, acepta que la URL empiece por eso.

Cuando quien manda en la navegación es el código, no un enlace, se usa el servicio `NavigationManager`:

```razor
@inject NavigationManager Navegador

@code {
    private void TrasGuardar(long id)
        => Navegador.NavigateTo($"productos/{id}");
}
```

```mermaid
graph LR
    A["Pulsas un enlace<br/>o NavigateTo"] --> B{"¿Quién resuelve?"}
    B -->|"Pantalla interactiva"| C["El enrutador del cliente<br/>CAMBIA LA PANTALLA<br/>sin documento nuevo"]
    B -->|"Pantalla estática"| D["Navegación mejorada:<br/>petición de contenido<br/>y parche del DOM"]
    C --> E["La URL y el desplazamiento<br/>se quedan como estaban"]
    D --> E

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Gmail. Al abrir un correo, la dirección pasa de `/inbox` a `/inbox/18c...` sin que la pantalla se caiga un instante: es exactamente la experiencia que estás montando aquí.

> ⚠️ **Advertencia:** a veces sí que quieres una recarga de verdad, por ejemplo cuando ha cambiado algo global de lo que el cliente no se entera. Para eso está `NavigateTo(url, forceLoad: true)`, que salta el enrutador y obliga al navegador a pedir la página al servidor; también puedes poner `data-enhance-nav="false"` en un enlace para que ese enlace concreto recargue.

> 🔧 **Truco:** si la navegación entre pantallas tarda (una que baja datos, por ejemplo), añade un `<Navigating>` dentro del `Router` con un "Cargando...": aparece solo mientras cambia la pantalla y se quita al llegar.

> 💡 **Consejo:** para moverte, usa enlaces de verdad (`NavLink` con `href`): son los que se pueden abrir en otra pestaña, copiar y compartir. `NavigateTo` se guarda para cuando la decisión la toma el código, como después de guardar.

## 6.4. Maquetas de página: la carcasa y sus secciones

Todas tus pantallas comparten barra, menú y pie. Esa carcasa es una maqueta, un componente que no pinta contenido propio sino el hueco que le manda cada pantalla.

```razor
@* Components/Layout/MainLayout.razor: la carcasa compartida *@
@inherits LayoutComponentBase

<div class="aplicacion">
    <nav class="barra">
        @* El menú de siempre *@
    </nav>
    <main>
        @Body
    </main>
</div>
```

`@Body` es donde entra la pantalla que pidió la URL: la maqueta decide el marco, la pantalla decide el contenido. La maqueta por defecto no se escribe en cada sitio: la fija el enrutador con `DefaultLayout` (que en la plantilla es `MainLayout`), y una pantalla concreta puede cambiar de maqueta con `@layout`.

```razor
@* Una pantalla con maqueta propia *@
@page "/productos/nuevo"
@layout PanelLayout

<h1>Nuevo producto</h1>
```

Para que una pantalla meta cosas en la propia maqueta (un título en la cabecera, una acción en la barra), existen las secciones: la maqueta abre el hueco y la pantalla lo rellena. Es el mismo oficio de las secciones de `RenderSectionAsync` de la unidad anterior, con otro nombre.

```razor
@* En la maqueta: el hueco *@
@using Microsoft.AspNetCore.Components.Sections

<SectionOutlet SectionName="titulo" />
<main>@Body</main>
```

```razor
@* En la pantalla: quien lo rellena *@
<SectionContent SectionName="titulo">
    <h1>Nuevo producto</h1>
</SectionContent>
```

| | Razor Pages (unidad anterior) | Blazor |
|---|---|---|
| **La maqueta es** | `_Layout.cshtml` con `RenderBody()` | Un componente con `LayoutComponentBase` y `@Body` |
| **El hueco de contenido** | `RenderBody()` | `@Body` |
| **Las secciones** | `RenderSectionAsync("nombre")` | `SectionOutlet` en la maqueta, `SectionContent` en la pantalla |
| **Quién la aplica** | `_ViewStart.cshtml` o la propia página | `DefaultLayout` del enrutador o `@layout` |

```mermaid
graph TD
    A["MainLayout<br/>la carcasa compartida"] --> B["La pantalla que pide la URL"]
    B --> C["Sus componentes"]
    A --> D["@Body<br/>aquí entra la pantalla"]
    E["@layout en una pantalla"] --> F["Otra maqueta<br/>solo para esa pantalla"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#9C27B0,color:#fff
```

📌 **Ejemplo real:** Instagram. La barra superior y la columna de la derecha están siempre; cambia solo el centro, que es donde entra la pantalla. Ese "siempre" es la maqueta.

> 💡 **Consejo:** una maqueta para toda la aplicación y `@layout` solo como excepción: una pantalla de entrada a pantalla completa o un panel distinto. Si cada pantalla trae su maqueta, pronto no habrá carcasa común que valga.

## 6.5. Consultas en la URL y página no encontrada

Una URL tiene dos zonas con oficios distintos, y separarlas es la mitad del asunto: la ruta decide qué pantalla se abre; la query, lo que va después del `?`, decide con qué datos abre.

```mermaid
graph TD
    A["tienda.com/productos/buscar?q=teclado&page=2"] --> B["Ruta: /productos/buscar<br/>decide QUÉ pantalla"]
    A --> C["Query: q=teclado y page=2<br/>decide QUÉ datos"]
    B --> D["@page y [Parameter]"]
    C --> E["[SupplyParameterFromQuery]"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#FF9800,color:#fff
```

La query no entra por la ruta: se pide aparte, con `[SupplyParameterFromQuery]`, y solo funciona en pantallas que tengan `@page`:

```razor
@* Pages/ProductosBuscar.razor *@
@page "/productos/buscar"

@code {
    // La URL /productos/buscar?q=teclado deja "teclado" en Busqueda
    [SupplyParameterFromQuery(Name = "q")]
    public string? Busqueda { get; set; }
}
```

`Name` se usa cuando el nombre de la query no es el de la propiedad; si coinciden, se omite. Los tipos que caben son los sencillos (`string`, `int`, `bool`, `decimal`, `Guid`), sus nulables y arrays de ellos.

| | Ruta (`/productos/7`) | Query (`/buscar?q=teclado`) |
|---|---|---|
| **Quién la compone** | Quien comparte el enlace o la aplicación | La aplicación o el usuario al filtrar |
| **Cómo la recibes** | `[Parameter]` desde el segmento `{Id}` | `[SupplyParameterFromQuery]` |
| **Para qué sirve** | Identificar el recurso | Filtros, orden y paginación |
| **¿Cambia la pantalla?** | Sí: otra dirección, otro componente | No: la misma pantalla con otros datos |

📌 **Ejemplo real:** YouTube. La dirección de un vídeo es `watch?v=abc123`: la ruta (`/watch`) decide que se abre el reproductor y la query (`v=abc123`) decide qué vídeo se carga dentro.

### La 404 tiene dos puertas

Cuando la dirección no corresponde a nada, hay dos caminos y la plantilla ya trae los dos montados. Si el fallo está en una ruta interna, manda el enrutador con su `NotFoundPage`; si alguien teclea una dirección que no existe en la barra, manda el middleware de códigos de estado, que la plantilla registra en `Program.cs` reejecutando `/not-found`.

```razor
@* Pages/NotFound.razor, el que trae la plantilla *@
@page "/not-found"
@layout MainLayout

<h3>Página no encontrada</h3>
<p>La dirección que has pedido no existe en esta aplicación.</p>
```

> 📝 **Nota:** el fragmento `<NotFound>...</NotFound>` del Router ya no sirve desde .NET 10: la vía correcta es `NotFoundPage`, que es lo que trae la plantilla. Si arrancas con el modelo de antes y "la 404 no se ve", casi siempre es por eso.

> ⚠️ **Advertencia:** una query mal escrita no es un 404: la pantalla abre igual y llega con los valores vacíos. Comprueba que tu pantalla sabe qué hacer cuando `Busqueda` es `null`, que es lo que pasa cada vez que alguien entra sin query.

> 💡 **Consejo:** la ruta identifica y la query filtra. Si estás dudando de en qué zona poner un valor, pregúntate: ¿cambiarlo debería abrir otra pantalla? Si la respuesta es no, va en la query.

## 6.6. Buenas prácticas

- **Una ruta, una pantalla**: `@page` en cada pantalla que se pueda pedir, con direcciones llanas y en minúscula
- **Restricción en toda ruta con parámetro**: `{Id:long}` y compañía, para que una URL mal formada no llegue siquiera a la pantalla
- **Enlaces de verdad para moverse**: `NavLink` y `href` de base; `NavigateTo` cuando la decisión es del código y `forceLoad` solo a sabiendas
- **Una maqueta para la aplicación**: `DefaultLayout` de arranque, `@layout` como excepción y secciones para lo que cada pantalla quiera meter en la carcasa
- **La 404 desde el día uno**: `NotFound.razor` en su sitio; mejor que el primer fallo de tu usuario acabe en una pantalla con cara
- **Ruta para identificar, query para filtrar**: con esa regla, las URLs se pueden leer

## 6.7. Reto: da direcciones a tu cliente de Funkos

> Monta el mapa de rutas de tu cliente, con ficha por identificador, búsqueda por query, menú activo y página de no encontrado, y comprueba que se navega sin recargas.

### 6.7.1. Contexto

**Paso 0:** en papel, dibuja el mapa de tu cliente: las pantallas como cajas y las direcciones como flechas entre ellas, incluida una flecha a "404" para lo que no exista. Después necesitas el SDK de .NET 11 y la guía del punto 00.

### 6.7.2. Mapa de rutas

| Ruta | Pantalla | Le llega |
|---|---|---|
| `/` | Portada del cliente | |
| `/funkos` | Listado de figuras | |
| `/funkos/{Id:long}` | Ficha de una figura | `Id`, con restricción `long` |
| `/funkos/buscar?q=` | Búsqueda | `q` con `[SupplyParameterFromQuery]` |
| Cualquier otra | No encontrado | `NotFound.razor` |

### 6.7.3. Retos

1. **En papel primero:** termina el mapa con las cinco direcciones de la tabla y las flechas de enlace entre pantallas; ese dibujo va al README
2. Crea las pantallas con su `@page`: portada, listado y ficha con `@page "/funkos/{Id:long}"` y su `[Parameter] public long Id`
3. Comprueba con **F12** que escribiendo la ficha directamente en la barra de direcciones responde **200**, y que `/funkos/abc` responde **404**: la restricción manda antes que la pantalla
4. Monta un menú con `NavLink` (portada con `Match="NavLinkMatch.All"` y listado) y comprueba con **F12** que la clase `active` salta de un enlace a otro según la URL
5. Navega del listado a la ficha pulsando el enlace y comprueba en la pestaña **Network** que no se pide un documento nuevo: la pantalla cambia sin recargar
6. Crea la búsqueda con `[SupplyParameterFromQuery(Name = "q")]` y comprueba que entrando a `/funkos/buscar?q=spider` la pantalla recibe el texto y filtra
7. Comprueba que una dirección inexistente (`/esto-no-existe`) muestra tu `NotFound.razor` y responde **404**

**Puntos extra:**

- Tras un "guardar" de mentira, llama a `NavigationManager.NavigateTo("/funkos")` y comprueba que vuelves al listado sin recarga
- Añade un `<Navigating>` con un "Cargando..." al `Router` y comprueba que aparece solo mientras cambia la pantalla
- Pónle a un enlace `data-enhance-nav="false"` y compara en **Network** la diferencia con el resto

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **`@page`** | Convierte un componente en pantalla con dirección, y una pantalla puede repetirla |
| **Enrutador** | `Router` que casa la URL con su pantalla, le pasa los parámetros y manda al `NotFoundPage` si nada case |
| **Parámetros y restricciones** | El segmento `{Id:long}` llega como `[Parameter]`; sin atributo, no llega |
| **Navegación sin recarga** | `NavLink` con su `active`, `NavigateTo` del código y navegación mejorada en modo estático |
| **Maqueta y secciones** | `DefaultLayout` con `@Body`, `@layout` excepcional y `SectionOutlet`/`SectionContent` |
| **Ruta y query** | La ruta identifica y se recibe con `[Parameter]`; la query filtra y se recibe con `[SupplyParameterFromQuery]` |
| **Comprobado** | Ficha **200** con número y **404** con texto; menú con `active`; navegación sin documento nuevo en **Network**; query `q=` recibida; `/esto-no-existe` en **404** con tu `NotFound.razor` |

**¿Qué viene después?**

En el siguiente punto encendemos la interactividad en el servidor: el circuito que mantiene cada sesión, lo que viaja en cada actualización por SignalR y cuánto cuesta de verdad mantener esa sesión abierta.
