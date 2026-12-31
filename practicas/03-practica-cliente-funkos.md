# Práctica 3: construcción del cliente de Funkos con Blazor

- [Práctica 3: construcción del cliente de Funkos con Blazor](#práctica-3-construcción-del-cliente-de-funkos-con-blazor)
  - [Objetivo](#objetivo)
  - [Descripción](#descripción)
  - [Tareas a realizar](#tareas-a-realizar)
  - [Tecnologías](#tecnologías)
  - [Estructura de proyecto](#estructura-de-proyecto)
  - [Formato de entrega](#formato-de-entrega)

---

## Objetivo

Construir, de principio a fin, el **cliente Blazor** completo para la gestión de una colección de **Funkos** (figuras de vinilo coleccionables): componentes reutilizables, CRUD con **formularios validados**, navegación con rutas, **estado centralizado**, interoperabilidad con el navegador, servicios de terceros, biblioteca compartida con su **huésped de escritorio**, pruebas y entrega publicada.

---

## Descripción

A lo largo de los puntos de la unidad has ido proponiendo (en los **Retos** finales de cada punto) las piezas de un mismo cliente. Esta práctica las junta todas en un único proyecto: en lugar de reescribir, refactorizas y amplías lo que ya hiciste.

**Contexto:** la tienda online de Funkos necesita su cliente de cara al usuario: consultar el catálogo, ver la ficha, crear y modificar figuras con su imagen, con identidad de usuario, favoritos compartidos, avatares de terceros y entrega publicada para navegador y escritorio.

Un Funko tiene, como mínimo, estas propiedades: `Id`, `Nombre`, `Categoria`, `Anio`, `PrecioReferencia`, `Imagen` (opcional), `Etiquetas` (opcional), `Activo` y `EsNovedad`.

> 💡 **Consejo:** Sigue las fases en orden. Cada fase parte de la anterior: en lugar de reescribir, refactorizas y amplías lo que ya construiste. Y recuerda el orden del oficio: primero el papel, después el código.

---

## Tareas a realizar

### 1. Diseña tu cliente en papel (punto 01)

- Dibuja el mapa de tu cliente: qué pantallas tiene, quién entra en cada una y qué datos pinta cada una.
- Anota para cada pantalla qué tres casas (servidor, cliente e híbrido) podrían alojarla y elige la tuya con los criterios del punto 01.

### 2. Los proyectos y la elección de modos (puntos 00 y 02)

> ⚠️ **Advertencia:** No empieces por el huésped de escritorio. Primero el cliente web que ya funciona; el escritorio entra cuando la biblioteca esté viva.

- Crea la solución con la biblioteca de componentes (`razorclasslib`), el cliente (`blazor` o `blazorwasm` según tu elección) y el proyecto de pruebas, con la guía del punto 00.
- Elige los modos con `@rendermode` página a página y justifica cada elección en el README; comprueba con F12 qué baja el navegador en tu modo (las DLL del cliente o la conexión **WS** del servidor).

### 3. Listado y tarjeta con estado (puntos 03 y 04)

- Escribe `TarjetaFunko` con sus `[Parameter]` y su evento `OnVerFicha`, y `ListadoFunkos` con su `@key` por `id`; monta el badge de novedad con `@if`.
- Dale estado a una pieza (filtro o contador de favoritos) con su manejador y comprueba con F12 que el cambio de estado repinta sin petición de documento nueva.

### 4. Buscador y alta con enlazado (punto 05)

- Monta el buscador con `@bind` y `@bind:event="oninput"` sobre el nombre y el desplegable de categoría con su `@bind` de cambio.
- Añade la zona de etiquetas que entra y sale con `@foreach`, quitando por referencia y con su `@key`; comprueba que la intro añade y que el botón quita la fila correcta aunque hayas reordenado.

### 5. Rutas, menú y maqueta (punto 06)

- Crea las pantallas con su `@page`: portada, `/funkos`, `/funkos/{Id:long}`, `/funkos/buscar?q=` y `/funkos/alta`; añade tu `NotFound.razor`.
- Monta la maqueta con `NavLink` (portada con `Match="NavLinkMatch.All"`) y comprueba que la clase `active` salta con la URL y que una dirección inexistente responde **404**.

### 6. La fábrica de tu elección: circuito o descarga (puntos 07 y 08)

- Si elegiste servidor: comprueba con F12 → **Network** → **WS** que los clics suben sin documentos nuevos y que F5 pierde el estado de las piezas mientras el repositorio en memoria sigue vivo.
- Si elegiste cliente: comprueba con F12 el orden del arranque (HTML, motor, DLL), anota el peso de la primera carga y la segunda visita en caché; y si pusiste `-pwa`, prueba el modo sin conexión sobre la publicación.

### 7. Formularios validados y la imagen del funko (punto 10)

- Monta el alta y la edición con `EditForm`, `DataAnnotationsValidator`, sus `Input*` y `ValidationMessage` por campo; valida en cliente y vuelve a comprobar la regla en el guardado.
- Sube la imagen con `InputFile` y su límite de tamaño; comprueba que un fichero mayor muestra tu aviso y que el envío inválido no genera petición en **Network**.

### 8. El navegador a tu servicio (punto 11)

- Implementa "Copiar enlace de la ficha" con `navigator.clipboard` desde un fichero de `wwwroot`, y confirma el resultado con tu aviso de interfaz.
- Cambia la función a módulo ES con `import` y libera la referencia que uses en `DisposeAsync`; comprueba con la consola abierta que no hay errores de JavaScript.

### 9. Favoritos y filtro con store central (punto 12)

- Crea `CatalogoStore` con primaria constructor y `System.Reactive`, registrada como singleton, con sus acciones como único camino de escritura.
- Suscríbela en tres piezas sin parentesco (cabecera, listado y panel) y comprueba que al marcar un favorito las tres se enteran sin `EventCallback` entre ellas.
- Persiste el filtro en `localStorage` y comprueba que tras F5 vuelve filtrado mientras los favoritos vuelven a cero.

### 10. Servicios de terceros en la pantalla (punto 13)

- Añade el avatar de cada figura con DiceBear y su respaldo de iniciales; comprueba con F12 → **Network** que la petición sale y que, si no llega, se pintan las iniciales sin errores en consola.
- Da de alta una fuente externa con tiempo de espera y sus tres estados; comprueba que al caerse, el resto de la pantalla sigue en pie con su aviso.
- **Puntos extra:** monta el mapa con LibMan y su `redimensionar()`, y añade el inicio de sesión con cuenta externa en el servidor.

### 11. La biblioteca y su ventana de escritorio (puntos 14 y 15)

- Extrae componentes, stores, modelos y estilos a la biblioteca y haz que el cliente web la referencie; comprueba que la app funciona idéntica y que su CSS llega por `_content/...`.
- Monta el huésped WPF con SDK Razor, TFM con versión de Windows, `AddWpfBlazorWebView()` y su `index.html` con `blazor.webview.js`; comprueba que la ventana abre con el listado pintado.

### 12. Dueños del catálogo (punto 16)

- Crea la aplicación con `-au Individual` (o monta Identity sobre la existente) y protege `/funkos/alta` con `@attribute [Authorize]` dentro de un `AuthorizeRouteView`.
- Monta la cabecera con `AuthorizeView` y el botón de alta con `Roles="Administrador"`; comprueba el mapa de accesos: visitante al login, cliente con aviso, administrador con pantalla.

### 13. Pruebas de verdad (punto 17)

- Escribe pruebas con bUnit de tarjeta, listado y formulario con sus servicios falsos, y pruebas de la store con acción y observable; rodea una pieza frágil de su `ErrorBoundary` y prueba su `Recover`.
- Ejecuta `dotnet test` y comprueba que todo sale en verde.

### 14. Rendimiento medido (punto 18)

- Carga el listado con 500 figuras de mentira, cuenta sus nodos con F12 → **Elements** y aplica `Virtualize`; vuelve a contar y anota las dos cifras en el README.
- Publica y compara el peso de la carpeta con y sin `-p:RunAOTCompilation=true`, anotando las dos medidas.

### 15. Documentación, accesibilidad y entrega (puntos 19)

- Documenta con `///` los parámetros y eventos de tus componentes sin silenciar CS1591 y rellena el catálogo de piezas en el README, con ejemplo copiable por componente.
- Recorre tus plantillas con teclado (etiquetas ligadas, botones nativos, `alt`) y anota lo corregido.
- Publica el cliente (sitio estático) y el huésped (`-r win-x64`); comprueba que la publicación responde **200** y que el `.exe` publicado abre la ventana con el listado.

---

## Tecnologías

| Tecnología | Para qué | Paquete NuGet |
|------------|----------|---------------|
| **.NET 11 + Blazor** | El cliente y su modelo unificado de modos | - |
| **ASP.NET Core Identity** | Usuarios, accesos y roles de administración | Incluido con `-au Individual` |
| **Repositorio en memoria** | Persistencia de laboratorio dentro del cliente | - |
| **System.Reactive** | La store central y sus observables | `System.Reactive` |
| **bUnit + NUnit + FluentAssertions + Moq** | Pruebas de componentes y stores | `bunit`, `NUnit`, `FluentAssertions`, `Moq` |
| **LibMan** | Librerías del cliente (mapa, si lo montas) | Herramienta: `Microsoft.Web.LibraryManager.Cli` |
| **WebView WPF** | El huésped de escritorio | `Microsoft.AspNetCore.Components.WebView.Wpf` |
| **C# 15** | Union types, primary constructors, colecciones, patrones | - |

---

## Estructura de proyecto

```
FunkosClient/
├── FunkosClient.slnx
├── FunkosClient.Components/   (biblioteca compartida)
│   ├── Componentes/
│   ├── State/
│   ├── Models/
│   └── wwwroot/
├── FunkosClient.Web/          (cliente: web o standalone, según tu elección)
│   ├── Program.cs
│   ├── Components/
│   │   ├── App.razor
│   │   ├── Routes.razor
│   │   └── Layout/
│   ├── Pages/
│   └── wwwroot/
├── FunkosClient.Wpf/          (huésped de escritorio)
│   ├── App.xaml.cs
│   ├── MainWindow.xaml
│   └── wwwroot/
├── FunkosClient.Test/
│   ├── Components/
│   └── State/
├── Dockerfile                 (si el modo elegido necesita servidor)
└── README.md
```

---

## Formato de entrega

- Repositorio en **GitHub** con la biblioteca, el cliente, el huésped de escritorio y el proyecto de pruebas, con commits incrementales (uno por fase).
- **README** con: qué es, cómo se ejecuta cada pieza, cómo se prueban, cómo se publica, el **catálogo de componentes** y una sección de *Decisiones tomadas* (qué modos elegiste y por qué, por qué esa store, qué dejaste en memoria y qué en el servidor).
- Las pruebas deben pasar en verde (`dotnet test`).
- La publicación del cliente debe servirse y responder **200** en su portada, y la del huésped debe abrir la ventana con el listado pintado; si elegiste el modo servidor, la aplicación debe arrancar desde su imagen (`docker run -p 8080:8080`) y responder en la portada.
