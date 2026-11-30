- [9. Convivencia: componentes dentro de páginas y controladores](#9-convivencia-componentes-dentro-de-páginas-y-controladores)
  - [9.1. Embeber un componente en una página Razor](#91-embeber-un-componente-en-una-página-razor)
  - [9.2. Inyección con los Tag Helpers de componentes](#92-inyección-con-los-tag-helpers-de-componentes)
  - [9.3. Embeber componentes en vistas de controlador](#93-embeber-componentes-en-vistas-de-controlador)
  - [9.4. Migrar por partes: la estrategia de convivencia](#94-migrar-por-partes-la-estrategia-de-convivencia)
  - [9.5. Buenas prácticas](#95-buenas-prácticas)
  - [9.6. Reto: embebe componentes de Funkos en tu tienda de siempre](#96-reto-embebe-componentes-de-funkos-en-tu-tienda-de-siempre)
    - [9.6.1. Contexto](#961-contexto)
    - [9.6.2. Mapa de embebedores](#962-mapa-de-embebedores)
    - [9.6.3. Retos](#963-retos)



# 9. Convivencia: componentes dentro de páginas y controladores

> 💡 **Punto de partida:** En la web de tu banco, la página de cuentas es de toda la vida (se pinta en el servidor, con su modelo y sus handlers) y, sin embargo, el gráfico de gastos del mes se mueve solo mientras tú miras. Nadie reescribió la página entera para conseguirlo: alguien montó una pieza nueva dentro de una página vieja. Esa convivencia es el asunto de este punto: ¿cómo se cuela un componente en una página Razor o en una vista de controlador, y por dónde empezar si la aplicación que tienes no la vas a rehacer de golpe?

En este punto aprenderás a embeber componentes en páginas Razor y en vistas MVC con el Tag Helper de componentes, a pasarles parámetros y a elegir su modo de render, a preparar un proyecto existente para ello, y a trazar la estrategia de migración por partes.

**Objetivos de aprendizaje:**

- Embeber un componente en una página Razor y en una vista de controlador con `<component>`
- Pasar parámetros desde la página al componente con el prefijo `param-`
- Explicar qué modo de render le va a cada embebedor y qué estado se pierde en el camino
- Preparar un proyecto existente: servicios, script de Blazor y punto de entrada del hub
- Decidir el orden de migración de una aplicación por partes

> 📝 **Nota:** seguimos con ProductosApp: en este punto la tienda de la unidad anterior, hecha de páginas y de controladores, acoge sus primeros componentes.

## 9.1. Embeber un componente en una página Razor

Embeber no es migrar: la página sigue siendo página, con su `PageModel` y sus handlers, y dentro cuelga una pieza nueva. El componente es el mismo `.razor` de siempre, con su estado y sus eventos; lo único que cambia es quién lo monta.

```cshtml
@* Pages/Index.cshtml: la página de siempre llamando a un componente *@
@page
@using MiTienda.Components
@model IndexModel
@{
    ViewData["Title"] = "Portada";
}

<h1>Portada de toda la vida</h1>

<component type="typeof(ContadorNovedades)" render-mode="ServerPrerendered" />
```

```razor
@* Components/ContadorNovedades.razor: un componente normal, con su estado *@
<p>Novedades vistas hoy: @visitas</p>
<button @onclick="Sumar">Una más</button>

@code {
    private int visitas;

    private void Sumar() => visitas++;
}
```

El recorrido de esta convivencia es el siguiente: la página se pinta en el servidor como siempre, el componente se pinta con ella (prerender) y, si su modo es interactivo, después se abre el circuito y su botón cobra vida.

```mermaid
graph TD
    A["La página Razor de siempre<br/>petición, modelo, handlers"] --> B["Su plantilla lleva<br/>la etiqueta component"]
    B --> C["Tu componente .razor<br/>con su estado y sus eventos"]
    C -->|"Se pinta con la página"| A
    C -->|"Modo interactivo"| D["El circuito de SignalR<br/>lo mantiene vivo"]
    D --> C

    style A fill:#2196F3,color:#fff
    style B fill:#607D8B,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Amazon. La página de producto es una pantalla de servidor de toda la vida y, dentro, el carrusel de recomendaciones se mueve por su cuenta: piezas nuevas dentro de casas viejas, que es como se construye el software de verdad.

> ⚠️ **Advertencia:** el estado inicial del prerender no sobrevive: cuando se establece la conexión, el componente nace de nuevo con su estado limpio. No guardes nada importante en el primer pintado; el dato que importa, se pide otra vez cuando el componente ya está vivo.

> 💡 **Consejo:** guarda los componentes embebidos en `Components/` (o en `Pages/Shared/` si sigues la convención de la plantilla) y nómbralos como piezas: `ContadorNovedades`, no `IndexParte2`.

## 9.2. Inyección con los Tag Helpers de componentes

La etiqueta `<component>` es un Tag Helper, y para que funcione en un proyecto existente hace falta preparar cuatro cosas. Esta es la lista completa, tal y como la recoge la guía de integración de .NET 10:

```csharp
// Program.cs: los servicios del modo servidor, junto a los tuyos
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();

// ... y el hub, después de los rutas de siempre
app.MapRazorPages();
app.MapBlazorHub();
```

| Preparación | Dónde va | Para qué |
|---|---|---|
| `_Imports.razor` | Raíz del proyecto | Los `@using` de los ficheros `.razor` que tenga el proyecto |
| `_ViewImports.cshtml` | `Pages/` y `Views/` | Los `@using` de los componentes y la etiqueta `component` en páginas y vistas |
| Etiqueta `<component>` + `HeadOutlet` | Maqueta (`_Layout.cshtml`) | Que el `<head>` de las páginas acepte títulos de componentes |
| Script `blazor.server.js` | Maqueta, antes de la sección de scripts | Que el navegador encienda la interactividad |
| `AddServerSideBlazor` + `MapBlazorHub` | `Program.cs` | Los servicios y la conexión del circuito |

El `_Imports.razor` de la raíz es el primer paso de la guía, pero ojo con lo que alcanza: el compilador se lo pasa a los `.razor` del proyecto, nunca a los `.cshtml`. Por eso los `@using` de los componentes que necesita una página o una vista van en su `_ViewImports.cshtml`, junto con el `@addTagHelper` que hace falta para que la etiqueta `component` exista.

> ⚠️ **Advertencia:** si al compilar aparece un `CS0246` nombrando un componente dentro de una vista, no es que falte la biblioteca: es que sus `@using` están en el fichero equivocado. Míralo en `Pages/_ViewImports.cshtml` y en `Views/_ViewImports.cshtml`, que son los que el compilador aplica a esas dos casas.

La maqueta es donde se ven las dos piezas que no son código C#: el `HeadOutlet` dentro de `<head>` y el script, colocado justo antes de la sección de scripts.

```cshtml
@* _Layout.cshtml: lo que se añade a la maqueta que ya tienes *@
<head>
    <base href="~/" />
    <component type="typeof(Microsoft.AspNetCore.Components.Web.HeadOutlet)"
               render-mode="ServerPrerendered" />
    @* ... el resto del head de siempre ... *@
</head>

@* ... el cuerpo de la maqueta ... *@

<script src="_framework/blazor.server.js"></script>
@await RenderSectionAsync("Scripts", required: false)
```

```mermaid
graph TD
    A["Tu proyecto Razor Pages o MVC<br/>ya funcionando"] --> B["_Imports.razor y _ViewImports.cshtml<br/>los @using de los componentes"]
    A --> C["La maqueta<br/>HeadOutlet y el script"]
    A --> D["Program.cs<br/>servicios y hub"]
    B --> E["La página puede usar<br/>la etiqueta component"]
    C --> E
    D --> E
    E --> F["Piezas nuevas<br/>DENTRO DE PÁGINAS VIEJAS"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#4CAF50,color:#fff
```

Y una de las preguntas de siempre: ¿y qué modo le pongo? El Tag Helper admite cinco, y elige el que la página necesita:

| `render-mode` | Qué hace |
|---|---|
| `Static` | Pinta y termina: sin interactividad |
| `Server` | Marcador de servidor: la interactividad se abre, pero sin primer pintado |
| `ServerPrerendered` | Pinta con la página y además deja el marcador: lo más usado |
| `WebAssembly` | Marcador de cliente: la pieza se hace interactiva cuando baja el programa |
| `WebAssemblyPrerendered` | Pinta ya y deja el marcador del cliente para cuando llegue |

Para pasarle datos, la página habla con el componente con el prefijo `param-` y el nombre de su propiedad:

```cshtml
@* La página manda datos al componente, como si fuera HTML con superpoderes *@
<component type="typeof(TarjetaProducto)" render-mode="ServerPrerendered"
           param-Producto="@Model.Producto" />
```

📌 **Ejemplo real:** La consola de administración de una tienda. Sus pantallas llevan años pintándose en el servidor y, dentro, los medidores y los gráficos se montan con la etiqueta `component`: la preparación (imports, maqueta, servicios y hub) se hizo una vez, y desde entonces solo se añaden etiquetas.

> 📝 **Nota:** si el proyecto ya tiene al menos un fichero `.razor`, .NET 10 incluye el script de Blazor solo; solo hace falta forzarlo (`<RequiresAspNetWebAssets>true</RequiresAspNetWebAssets>`) en proyectos sin ni un componente. Y en .NET 10 el script se referencia con su huella, igual que viste en el punto 8.

> ⚠️ **Advertencia:** el orden importa: `MapBlazorHub` después de los rutas de las páginas, y el script en la maqueta, antes de la sección de scripts. Si el componente se pinta pero no obedece al ratón, casi siempre falta una de las dos.

> 💡 **Consejo:** el mismo componente funciona embebido con cualquiera de los cinco modos: empieza por `ServerPrerendered`, que es el que combina primera pintada y vida interactiva.

## 9.3. Embeber componentes en vistas de controlador

En la visión MVC no cambia el oficio: la misma etiqueta, en la vista `.cshtml` de siempre, con el mismo modo y el mismo `param-`. Lo único que se diferencia es dónde vives y a quién le pasas los datos.

```cshtml
@* Views/Home/Index.cshtml: la vista MVC con su componente dentro *@
@using MiTienda.Components
@{
    ViewData["Title"] = "Inicio";
}

<h1>Panel de la tienda</h1>

<component type="typeof(ContadorNovedades)" render-mode="ServerPrerendered" />

<component type="typeof(TarjetaProducto)" render-mode="ServerPrerendered"
           param-Producto="@Model.ProductoDestacado" />
```

| | Página Razor | Vista de controlador |
|---|---|---|
| **Dónde pones `<component>`** | En el `.cshtml` de la página | En el `.cshtml` de `Views/...` |
| **Los datos llegan** | Del `PageModel` | Del `ViewModel` que manda el controlador |
| **Los mismos modos** | Los cinco | Los mismos cinco |
| **Los mismos `param-`** | Sí | Sí |

```mermaid
graph LR
    P["Página Razor<br/>su PageModel"] --> C["La etiqueta component<br/>EN LAS DOS CASAS"]
    V["Vista de controlador<br/>su ViewModel"] --> C
    C --> K["Tu componente .razor<br/>MISMO CÓDIGO"]
    K --> M["Los cinco modos<br/>los mismos"]
    M --> N["Los param-<br/>los mismos"]

    style P fill:#2196F3,color:#fff
    style V fill:#FF9800,color:#fff
    style C fill:#607D8B,color:#fff
    style K fill:#9C27B0,color:#fff
    style M fill:#4CAF50,color:#fff
    style N fill:#4CAF50,color:#fff
```

Y si además quieres que la aplicación tenga rutas de componente (que un `@page` se pida dentro de tu app MVC), el camino es montar un `App` con su `Router`, servirlo desde una vista `_Host` y dejar una ruta de reserva que lo recoja:

```cshtml
@* Views/Home/_Host.cshtml: la puerta de entrada de los componentes con ruta *@
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

<component type="typeof(App)" render-mode="ServerPrerendered" />
```

```csharp
// Program.cs: la ruta de reserva, después de las rutas MVC
app.MapFallbackToController("Blazor", "Home");
```

📌 **Ejemplo real:** Un CRM interno de empresa: sus vistas de toda la vida siguen resolviendo altas y listados, y dentro lleva calculadoras y paneles de gráficos que son componentes nuevos. Nadie se juega una reescritura; se gana terreno pieza a pieza.

> 💡 **Consejo:** si la página puede con el componente pero el componente necesita comodidades de la vista (vistas parciales, secciones de la maqueta), al revés no funciona: la convivencia va en una sola dirección, y esa lógica se convierte en componente.

## 9.4. Migrar por partes: la estrategia de convivencia

La pregunta que viene después de "¿cómo se embebe?" es "¿por dónde empiezo?". La respuesta, si la aplicación es grande, nunca es "por el principio": es por donde más duele y menos arriesga.

```mermaid
flowchart TD
    A{"¿Qué pantalla toca?"} -->|"Es nueva"| B["Nace como componente<br/>NADA QUE MIGRAR"]
    A -->|"Es vieja y pide a gritos<br/>interacción en vivo"| C["Es candidata a migrarse<br/>PRIMERA OLA"]
    A -->|"Es vieja y solo lee"| D["Se queda como está<br/>ES ESTÁTICA Y BARATA"]
    A -->|"Se toca por otro motivo"| E["Aprovecha el viaje<br/>Y SE MIGRA"]
    C --> F["Una pieza ya conviviendo<br/>con el resto intacto"]
    E --> F

    style A fill:#607D8B,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#4CAF50,color:#fff
```

| Orden | Qué se hace | Por qué primero |
|---|---|---|
| **1** | Todo lo nuevo, ya sea componente | No hay código que romper |
| **2** | Las pantallas con más interacción (buscadores, formularios en vivo) | Ahí Blazor aporta de verdad |
| **3** | Las páginas de lectura | Se quedan estáticas: cuestan centavos |
| **4** | Lo que se migra al ser tocado | Cada modificación aprovecha el viaje |

📌 **Ejemplo real:** Una compañía de seguros con su calculadora de primas: la calculadora se convierte en componente y se embebe en la página de contrato existente; el contrato, con sus validaciones de servidor probadas, no se mueve. La convivencia no es un estado intermedio incómodo: es el destino normal de las aplicaciones que ya funcionan.

> ⚠️ **Advertencia:** migrar de golpe ("hoy reescribimos todo") es la forma clásica de no terminar. Cada pieza embebida es reversible por separado: si una no convence, vuelve a ser una página; migrar poco y comprobado siempre gana a migrar todo y a medias.

> 📝 **Nota:** si vienes de los Retos de la unidad anterior, la prueba de que convive bien es la de siempre: la página responde **200**, el componente pintado aparece ya en el HTML de la respuesta y, si es interactivo, su botón cambia el estado sin que se pida la página otra vez.

## 9.5. Buenas prácticas

- **Lo nuevo, componente desde el día uno**: no crees deuda nueva en código viejo
- **Embeber no es migrar**: la página conserva su modelo y sus handlers; el componente, su estado
- **`ServerPrerendered` de serie**: en lo embebido, primera pintada y vida interactiva con el mismo modo
- **El estado del prerender no cuenta**: lo importante se vuelve a pedir cuando el componente está vivo
- **Prepara el proyecto entero una vez**: servicios, hub, script, imports de la raíz y `_ViewImports`, y luego solo añades etiquetas
- **Migra al tocar**: la próxima modificación de una pantalla vieja es su turno

## 9.6. Reto: embebe componentes de Funkos en tu tienda de siempre

> En vez de rehacer tu tienda, le cuelgas piezas nuevas: un contador de novedades que reacciona y una tarjeta que llega con datos de la página, en las dos visiones.

### 9.6.1. Contexto

**Paso 0:** en papel, lista los embebedores: qué componente nuevo va en qué página y qué datos le pasa. La tienda es la de la unidad anterior, en sus dos visiones, y la guía de comandos es la del punto 00.

### 9.6.2. Mapa de embebedores

| Componente nuevo | Dónde se embebe | Datos que recibe | Modo |
|---|---|---|---|
| `ContadorNovedades` | Portada | Ninguno | `ServerPrerendered` |
| `TarjetaProducto` | Ficha de producto | `param-Producto` | `ServerPrerendered` |
| `ResumenEstatico` | Listado | Ninguno | `Static`, para comparar |

### 9.6.3. Retos

1. **En papel primero:** termina el mapa de embebedores y pégalo en el README
2. Prepara el proyecto una sola vez: `_Imports.razor` en la raíz, `@using` de los componentes y `@addTagHelper` en `Pages/_ViewImports.cshtml` y en `Views/_ViewImports.cshtml`, `HeadOutlet` y el script en la maqueta, `AddServerSideBlazor()` en los servicios y `MapBlazorHub()` después de los rutas; comprueba que compila
3. Crea `ContadorNovedades.razor` con su estado y su botón; comprueba con **F12** que su marcado llega **ya pintado** en la respuesta HTML de la portada
4. Comprueba que el botón del contador cambia el número **sin que se pida la página otra vez**; si no responde, revisa el orden de `MapBlazorHub` y la presencia del script en la maqueta

**Visión Razor Pages:**

5. Embebe el contador en `Pages/Index.cshtml` con `<component type="typeof(ContadorNovedades)" render-mode="ServerPrerendered" />` y comprueba con **F12** que la portada responde **200** con el componente dentro
6. Embebe `TarjetaProducto` en la ficha con `param-Producto="@Model.Producto"` y comprueba que el componente pinta los datos que mandó la página

**Visión MVC:**

7. Embebe el mismo contador en `Views/Home/Index.cshtml` con su `@using` y comprueba que se comporta igual que en la visión de páginas
8. Embebe `ResumenEstatico` con `render-mode="Static"` y comprueba con **F12** que su botón no responde: no hay circuito, no hay vida

**Puntos extra:**

- Monta la ruta de reserva con `MapFallbackToController` y una vista `_Host` para que un componente con `@page` se pida dentro de la aplicación MVC
- Cambia un embebedor a `WebAssemblyPrerendered` y compara en **Network** qué cambia en la primera carga

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Convivencia** | La página sigue siendo página y dentro cuelga un componente con su estado y sus eventos |
| **Tag Helper de componentes** | `<component type render-mode param-...>`: la etiqueta que monta piezas en páginas y vistas |
| **Cinco modos** | `Static`, `Server`, `ServerPrerendered`, `WebAssembly` y `WebAssemblyPrerendered` |
| **Preparación** | `_Imports.razor` en la raíz, `_ViewImports.cshtml` en páginas y vistas, maqueta con `HeadOutlet` y script, `AddServerSideBlazor` y `MapBlazorHub` |
| **Dirección única** | La página puede usar componentes; el componente no puede usar comodidades de la vista |
| **Migración por partes** | Lo nuevo como componente, lo interactivo primero, lo de lectura quieto y lo viejo al tocarse |
| **Comprobado** | Componente pintado en el HTML de la respuesta (**F12**), botón vivo sin recarga, `Static` sin vida, `param-` recibido en las dos visiones, **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto la conversación se pone seria: los formularios dentro de los componentes, con su validación en el cliente y en el servidor, y los mensajes donde el usuario los entiende.
