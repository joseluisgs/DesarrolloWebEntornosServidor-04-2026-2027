- [1. Arquitectura de componentes web y redirección de ejecución](#1-arquitectura-de-componentes-web-y-redirección-de-ejecución)
  - [1.1. Del documento HTML al componente](#11-del-documento-html-al-componente)
  - [1.2. Dónde corre el código: servidor, cliente e híbrido](#12-dónde-corre-el-código-servidor-cliente-e-híbrido)
    - [Qué es el servidor](#qué-es-el-servidor)
    - [Qué es WebAssembly](#qué-es-webassembly)
  - [1.3. Redirección de ejecución: quién pinta y quién ejecuta](#13-redirección-de-ejecución-quién-pinta-y-quién-ejecuta)
  - [1.4. El ciclo de una petición de componente](#14-el-ciclo-de-una-petición-de-componente)
  - [1.5. Criterios de elección entre arquitecturas](#15-criterios-de-elección-entre-arquitecturas)
  - [1.6. Blazor: de dónde viene y qué aporta](#16-blazor-de-dónde-viene-y-qué-aporta)
    - [Qué aporta](#qué-aporta)
  - [1.7. Blazor frente a Vue y Angular](#17-blazor-frente-a-vue-y-angular)
    - [WebAssembly frente a los frameworks de JavaScript](#webassembly-frente-a-los-frameworks-de-javascript)
  - [1.8. Buenas prácticas](#18-buenas-prácticas)
  - [1.9. Reto: arranca el cliente de Funkos y decide dónde corre](#19-reto-arranca-el-cliente-de-funkos-y-decide-dónde-corre)
    - [1.9.1. Contexto](#191-contexto)
    - [1.9.2. Modelo de datos](#192-modelo-de-datos)
    - [1.9.3. Almacenamiento](#193-almacenamiento)
    - [1.9.4. Retos](#194-retos)



# 1. Arquitectura de componentes web y redirección de ejecución

> 💡 **Punto de partida:** Abres Discord en el navegador, escribes un mensaje y aparece en la lista al instante, sin que la página se recargue. Detrás de ese "sin recargar" hay una decisión que alguien tomó hace años: ¿quién tiene que estar vivo para reaccionar a tu tecla, el servidor o tu navegador? Y cuando la misma aplicación se abre en una ventana de Windows, ¿sigue siendo la misma aplicación? En este punto pintas el mapa de las arquitecturas de componentes y aprendes a ver quién pinta y quién ejecuta cada cosa.

En este punto aprenderás a distinguir una página que solo pinta de un componente que se entera de sus datos, a ubicar las tres casas donde puede vivir la lógica de la interfaz, a seguir el ciclo completo de una petición de componente y a elegir arquitectura con una tabla de decisión.

**Objetivos de aprendizaje:**

- Distinguir una página que pinta de un componente que guarda estado y reacciona
- Explicar las tres arquitecturas y decir en cuál corre la lógica de cada una
- Definir qué es el servidor, qué es WebAssembly y en qué se diferencia un framework de JavaScript
- Definir la redirección de ejecución y qué devuelve el servidor en cada caso
- Seguir las cuatro fases de una petición: recibido, renderizado, enviado y vuelta a pintar
- Elegir arquitectura para un caso concreto y justificar la elección por escrito

> 📝 **Nota:** seguimos con ProductosApp, que en la unidad anterior estaba hecho de páginas Razor Pages y controladores MVC. A partir de aquí su interfaz empieza a vivir en componentes.

## 1.1. Del documento HTML al componente

Toda la web empieza igual: el navegador pide un documento y el servidor devuelve HTML para que el navegador lo pinte. Ese documento es un muñeco de trapo: sabe lo que le han escrito y nada más. Un componente es otra cosa: es una pieza de la interfaz que además guarda sus datos y se vuelve a pintar sola cuando esos datos cambian.

La diferencia se ve en cómo responde a un clic. Esta es la página de siempre: para cambiar lo que se ve, hace falta pedir la página otra vez.

```html
<!-- Página de siempre: el documento lo escribió entero el servidor -->
<h1>Productos activos</h1>

<a href="/productos?categoria=auriculares">Ver auriculares</a>

<ul>
    <li>Auriculares Pro, 79,99 EUR</li>
    <li>Altavoz Mini, 49,99 EUR</li>
</ul>
```

Esta es la misma pantalla trabajada como componente: la pieza conoce sus datos, decide qué enseñar y se repinta sin pedirle nada al servidor.

```razor
<!-- Pages/Productos/Lista.razor: la pieza guarda sus datos y se repinta sola -->
<h3>Productos activos (@productos.Count)</h3>

<button @onclick="Filtrar">Solo novedades</button>

<ul>
    @foreach (var p in visibles)
    {
        <li>@p.Nombre, @p.Precio EUR</li>
    }
</ul>

@code {
    private List<Producto> productos = RepositorioProductos.ObtenerTodos();
    private List<Producto> visibles = productos;

    private void Filtrar()
    {
        visibles = productos.Where(p => p.EsNovedad).ToList();
        // Al terminar, el componente se vuelve a pintar solo:
        // nadie ha pedido la página otra vez
    }
}
```

El componente tiene tres piezas que la página de siempre no tiene: un estado (`visibles`), un manejador (`Filtrar`) y una plantilla que se dibuja de nuevo cuando algo de eso cambia. Las tres cosas juntas son lo que este curso llama componente.

| | Página de siempre | Componente |
|---|---|---|
| **Qué pinta** | El documento entero que manda el servidor | Una pieza con su propio estado |
| **De dónde salen los datos** | Del servidor, en cada petición | De su estado y de quien se los pase |
| **Qué pasa al pulsar** | Una petición nueva y otra página | Se repinta la pieza, sin petición |
| **Quién decide el contenido** | El servidor, siempre | El componente, con su estado |

![Componentes con su estado dentro del HTML del documento](./images/ms-learn-blazor-components-in-html.png)

📌 **Ejemplo real:** Instagram. Cuando pulsas "Me gusta", el corazón se pinta y el contador sube sin que la página se recargue: la pieza que enseña la foto guarda el número y se vuelve a pintar sola.

```mermaid
graph TD
    A["La página de siempre"] --> B["El servidor manda<br/>el documento entero"]
    B --> C["El navegador lo pinta<br/>y se queda quieto"]
    C --> D["Un clic es una petición nueva<br/>Y OTRA PÁGINA ENTERA"]
    E["El componente"] --> F["Guarda su estado<br/>y tiene su manejador"]
    F --> G["Se vuelve a pintar<br/>solo con su pieza"]
    G --> H["Un clic cambia el estado<br/>SIN PEDIR LA PÁGINA"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#607D8B,color:#fff
    style D fill:#f44336,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#FF9800,color:#fff
    style G fill:#FF9800,color:#fff
    style H fill:#4CAF50,color:#fff
```

> 💡 **Consejo:** un componente debería caber en una pantalla de código. Si no cabe, probablemente son dos: cada pieza con una responsabilidad es la que se repinta, se prueba y se reutiliza sola.

## 1.2. Dónde corre el código: servidor, cliente e híbrido

El código de tu interfaz puede vivir en tres casas distintas, y la casa decide casi todo: lo que viaja por la red, lo que cuesta y cuándo se paga. La diapositiva de abajo compara las cuatro arquitecturas web que se han sucedido antes de la tuya: la tradicional, la de página única con JavaScript y Blazor en las dos formas en que se presentaba entonces.

![Las cuatro arquitecturas web comparadas: tradicional, de página única, Blazor de cliente y Blazor de servidor](./images/yt-7Z96NTJKzBY-maxresdefault.jpg)

> ⚠️ **Advertencia:** la diapositiva usa la nomenclatura antigua, con "Blazor de cliente" y "Blazor de servidor" como proyectos distintos. En .NET 10 los dos son modos de render de una misma aplicación; esa aclaración es justo el asunto del punto 02.

Antes de repartir la lógica entre casas conviene fijar qué significa cada palabra, porque sobre ese vocabulario se apoya todo el punto.

### Qué es el servidor

Un servidor es una máquina encendida las 24 horas, conectada a Internet, donde viven tu programa y tus datos. Cuando escribes una dirección y pulsas Enter, tu navegador le manda una petición y el servidor le devuelve lo que pidió: un documento HTML, una imagen o un catálogo en JSON.

Que "la lógica corra en el servidor" quiere decir que ahí se ejecutan tus métodos: el navegador manda el aviso de que has pulsado un botón y recibe el marcado ya calculado. El programa nunca baja a la máquina de quien te mira.

Y tu propio ordenador puede ser servidor mientras dure la sesión: al escribir `dotnet run` y leer `Now listening on: http://localhost:5148`, has puesto tu programa a atender peticiones en ese puerto.

📌 **Ejemplo real:** Netflix. Quién decide qué portada te enseña ahora mismo es su servidor, no tu navegador: el navegador se limita a pintar la respuesta con sus cuadros y sus letras.

> 💡 **Analogía:** el servidor es el mostrador de una tienda y el navegador, la bolsa de casa. Las decisiones se toman en el mostrador; a casa solo te llevas lo comprado.

### Qué es WebAssembly

WebAssembly (wasm, para abreviar) es un formato de instrucciones binarias que el navegador ejecuta dentro de una máquina virtual, sin instalar nada. Se publicó en 2017, cuando los navegadores principales empezaron a soportarlo, y es norma del W3C desde 2019: nació para lo que antes resolvían los plugins, correr código compilado dentro de la página.

Tres ideas para no perderse:

- No es un lenguaje ni un framework de interfaz: es la plataforma donde corre ese código compilado
- Tu C# no se traduce a JavaScript: se compila a código intermedio y el motor de .NET, compilado a WebAssembly, lo ejecuta en la página junto con tus ensamblados
- Se ve entero con **F12**: el motor baja como `dotnet.native.wasm` y tus ensamblados como ficheros `.wasm`

| Cuestión | Motor de JavaScript | Motor de WebAssembly |
|---|---|---|
| **Qué ejecuta** | Ficheros `.js` | Instrucciones binarias `.wasm` |
| **Quién lo trae** | El navegador, de serie | El navegador, de serie desde 2017 |
| **Qué lo usa** | Vue, Angular, React y tu JavaScript | Blazor en cliente, Figma, Google Earth, los juegos de Unity |

> ⚠️ **Advertencia:** WebAssembly no toca el DOM, ni el disco, ni la cámara por su cuenta: para todo eso hay que pasar por JavaScript. Ese puente es el punto 11, y no es una carencia puntual, es cómo está diseñado.

📌 **Ejemplo real:** Figma, el editor de diseño de tantas clases, dibuja en el navegador con un motor escrito en C++ compilado a WebAssembly. La misma idea que Blazor: un lenguaje compilado corriendo dentro de la página.

> 💡 **Consejo:** con **F12** → **Network**, filtrando por `.wasm`, ves el motor y tus ensamblados. Si la aplicación está en modo servidor, no verás ninguno: esa es la diferencia entera entre las dos casas.

| Casa | Dónde corre la lógica de la interfaz | Qué viaja por la red | Cuándo se paga el coste |
|---|---|---|---|
| **Servidor** | En el servidor, en una sesión viva por usuario | El HTML inicial y después trozos de interfaz | Mientras el usuario está dentro |
| **Cliente** | En el navegador, dentro de WebAssembly | El programa entero al cargar y JSON después | Al cargar la página |
| **Híbrido** | En el servidor o en el navegador, según el huésped | Lo que cada huésped precise | Como el huésped que se elija |

```bash
# La misma plantilla, dos de las tres casas
dotnet new blazor -n TiendaClient -int Server       # la lógica se queda en el servidor
dotnet new blazor -n TiendaClient -int WebAssembly  # la lógica baja al navegador

# La tercera casa (escritorio) se monta con la misma biblioteca de componentes,
# y eso es lo que se ve en el punto 15
```

```mermaid
graph TD
    A["La misma interfaz"] --> B["Servidor<br/>la lógica vive en el servidor"]
    A --> C["Cliente<br/>la lógica baja al navegador"]
    A --> D["Híbrido<br/>la misma biblioteca, varios huéspedes"]
    B --> E["Viaja HTML inicial<br/>y trozos de interfaz"]
    C --> F["Baja el programa<br/>y viaja JSON"]
    D --> G["Cada huésped sirve<br/>sus ficheros y sus servicios"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#FF9800,color:#fff
    style G fill:#9C27B0,color:#fff
```

📌 **Ejemplo real:** AulaChat, el chat de clase, tiene la misma biblioteca de componentes montada en una aplicación de navegador y en una ventana de Windows: dos casas, un solo código de interfaz.

> 💡 **Consejo:** la casa no la elige el programador por su gusto, la elige la aplicación por sus circunstancias. Y la buena noticia es que en .NET 10 las tres pueden convivir en el mismo proyecto; preparar el terreno para eso es a lo que va el punto 02.

## 1.3. Redirección de ejecución: quién pinta y quién ejecuta

Redirigir la ejecución es decidir en qué lado se ejecuta la lógica de la interfaz. El servidor, al recibir la petición, tiene delante dos caminos: responder con el documento terminado, o mandar lo necesario para que la lógica siga viva en el navegador.

```mermaid
graph TD
    A["Una petición tuya"] --> B{"¿Qué devuelve<br/>el servidor?"}
    B -->|"HTML"| C["Documento terminado<br/>el navegador lo pinta y se olvida"]
    B -->|"Un proceso"| D["Sesión viva<br/>la lógica sigue corriendo"]
    C --> E["Cada interacción nueva<br/>ES OTRA PETICIÓN"]
    D --> F["Cada interacción nueva<br/>VUELVE AL SERVIDOR SIN RECARGAR"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#4CAF50,color:#fff
```

Cuando el camino es el primero, la respuesta es un HTML que el navegador pinta y olvida:

```http
GET / HTTP/1.1
Host: localhost:5000

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html>
    <head><title>ProductosApp</title></head>
    <body>
        <h1>Productos activos</h1>
        <!-- el documento entero, escrito aquí -->
    </body>
</html>
```

Cuando el camino es el segundo, esa misma petición baja además el programa, y a partir de ahí la conversación no se corta: el navegador ejecuta y solo consulta al servidor cuando de verdad hace falta.

> 💡 **Analogía:** el servidor es como el camarero de un restaurante. Puede traerte la carta impresa y marcharse (HTML), o puede quedarse a tu lado, anotar cada cambio que pides y actualizar la mesa sobre la marcha (un proceso vivo). La carta es barata y se tira; el camarero cuesta lo que dure la cena.

📌 **Ejemplo real:** Gmail. Mientras escribes un correo, cada tecla puede viajar al servidor y traer de vuelta solo lo que cambia: la lógica de "lo que estás viendo" sigue viva en algún sitio, y esa es exactamente la pregunta del apartado.

> ⚠️ **Advertencia:** que la lógica corra en el navegador no significa que el servidor deje de mandar: la primera página, los ficheros del programa y los datos siguen saliendo de él. Nadie "sustituye" al servidor; cambia de papel.

> 💡 **Para el examen:** la redirección de ejecución es el eje que separa las tres arquitecturas: o el servidor devuelve HTML y cierra la petición, o devuelve un proceso y la conversación continúa. No hay un tercer camino.

## 1.4. El ciclo de una petición de componente

Cada pieza de la interfaz recorre siempre el mismo ciclo, en cuatro fases: se recibe, se renderiza, se envía y, si algo cambia, se vuelve a pintar. El dibujo de abajo es el mapa que usan los tres modos, porque los tres acaban hablando con el DOM de la misma manera.

![El camino entre los componentes, Blazor y el DOM: eventos hacia arriba, árbol de render y diferencias hacia abajo](./images/ms-learn-blazor-dom-interaction.png)

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor
    participant C as Componente

    Note over N,C: Fase de arranque
    N->>S: Pide la página
    S->>C: Recibe y renderiza el componente
    C-->>S: Devuelve el HTML con su estado
    S-->>N: Respuesta enviada
    Note over N,C: Fase de interacción
    N->>S: El usuario pulsa un botón
    S->>C: Ejecuta el manejador
    C-->>S: Estado nuevo, se vuelve a pintar
    S-->>N: Solo lo que ha cambiado
```

Un componente mínimo basta para ver las cuatro fases en acción:

```razor
<!-- Pages/Contador.razor -->
<p>Pulsaciones: @total</p>

<button @onclick="Sumar">Sumar</button>

@code {
    private int total;

    private void Sumar() => total++;
}
```

| Fase | Qué pasa | Quién la hace | Qué se ve |
|---|---|---|---|
| **1. Recibido** | Llega la petición y se localiza el componente | El servidor o el cliente, según la casa | Todavía nada |
| **2. Renderizado** | El componente calcula su marcado con el estado actual | El componente | El HTML de la pieza |
| **3. Enviado** | El marcado viaja al navegador | La red | La pieza en pantalla |
| **4. Vuelta a pintar** | El manejador cambia el estado y solo se envía lo nuevo | El componente | La pieza actualizada |

📌 **Ejemplo real:** Glovo. Cuando repartidor y cocina actualizan el pedido, la pantalla del seguimiento se mueve sola: cada cambio dispara el ciclo entero de una pieza concreta, sin que tú recargues nada.

> 🔧 **Truco:** con **F12** en la pestaña **Network** sabes en dos segundos de qué casa hablas: si ves una conexión **WS** abierta, la lógica vive en el servidor; si ves ficheros `.dll` bajando, vive en el navegador.

> 💡 **Consejo:** ante la duda de por qué algo no se pinta, mira primero la petición con **F12** y después el código. Casi siempre la respuesta está en la red.

## 1.5. Criterios de elección entre arquitecturas

Con las tres casas sobre la mesa, elegir es responder a una sola pregunta: ¿quién tiene que pagar el coste de esta aplicación, mi servidor o el navegador del usuario? La tabla y el diagrama son la versión corta de esa conversación.

```mermaid
flowchart TD
    A{"¿Qué exige<br/>tu aplicación?"} --> B["Que la lógica no salga<br/>del servidor y se actualice de golpe"]
    A --> C["Que funcione sin conexión<br/>o sin servidor propio"]
    A --> D["La misma interfaz en<br/>navegador y escritorio"]
    B --> E["Servidor"]
    C --> F["Cliente"]
    D --> G["Híbrido"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#FF9800,color:#fff
    style G fill:#9C27B0,color:#fff
```

| Si tu aplicación... | Casa que encaja | Por qué |
|---|---|---|
| **Tiene lógica secreta** y muchos usuarios a la vez | **Servidor** | El programa no baja y cada sesión es barata de arrancar |
| **Trabaja sin conexión** o se instala en el equipo | **Cliente** | Una vez bajado, el programa no vuelve a pedir nada |
| **Quiere la misma interfaz** en navegador y escritorio | **Híbrido** | La biblioteca de componentes se escribe una vez |
| **Solo necesita páginas informativas** | Servidor estático | No hace falta lógica viva en ninguna parte |

📌 **Ejemplo real:** Google. El buscador devuelve resultados como documentos que el servidor escribe de cabo a rabo, mientras que su mapa baja un programa grande a la primera carga y después trabaja solo: dos respuestas distintas a dos preguntas distintas.

> ⚠️ **Advertencia:** no elijas arquitectura por el nombre bonito ni porque la esté usando tu aplicación favorita. Elige por quién paga el coste y por qué circunstancias tiene tu proyecto; una decisión de arquitectura mal puesta se paga en cada despliegue.

## 1.6. Blazor: de dónde viene y qué aporta

Blazor no apareció ayer por capricho: es la respuesta de Microsoft a una pregunta vieja, cómo hacer interfaces de navegador sin salir de .NET. Y su historia, que es corta si la comparamos con la del resto del oficio, se puede contar en seis hitos.

```mermaid
graph LR
    A["2017<br/>Steve Sanderson<br/>lo muestra en NDC Oslo"] --> B["feb 2018<br/>Proyecto experimental<br/>oficial de ASP.NET"]
    B --> C["abr 2019<br/>Vista previa oficial<br/>Blazor Server con 3.0"]
    C --> D["may 2020<br/>Blazor WebAssembly 3.2<br/>listo para producción"]
    D --> E["2023<br/>.NET 8: un solo proyecto<br/>con varios modos"]
    E --> F["Hoy<br/>.NET 10:<br/>la Blazor Web App unificada"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#9C27B0,color:#fff
```

El primer prototipo, en 2017, ejecutaba .NET dentro del navegador apoyándose en WebAssembly, el estándar que permite correr código compilado en la página sin instalar plugins. Entre medias llegó también el híbrido de escritorio y móvil con .NET MAUI, y en 2023 la apuesta se cerró con el modelo unificado que estás estudiando en el punto 02.

> 📝 **Nota:** el nombre lo explica su autor: Browser + Razor, el navegador con el lenguaje de plantillas que Microsoft usa desde 2010. Si el nombre te sonaba raro, ya sabes de dónde sale.

📌 **Ejemplo real:** AulaChat. El chat de clase comparte sus modelos, su procesador de comandos y su store entre la aplicación de navegador y la ventana de Windows: ese escribirlo una vez y servirlo en dos sitios es exactamente lo que aporta elegir el mismo lenguaje en las dos partes.

### Qué aporta

La historia está bien, pero lo que importa es lo que pone sobre la mesa de tu proyecto cada día:

| Lo que aporta | En la práctica diaria |
|---|---|
| **C# de extremo a extremo** | La misma sintaxis en la interfaz y en el servidor, con los mismos tipos en los dos lados |
| **Código compartido** | Las mismas clases, validaciones y librerías NuGet en cliente y servidor |
| **Herramientas de .NET** | IntelliSense, puntos de parada que cruzan del navegador al servidor y `dotnet watch` |
| **Modelo de componentes** | Plantilla, estado y eventos, el patrón que enseñaron Vue, Angular y React |
| **Páginas sin JavaScript** | El servidor puede pintar la página entera sin mandar el marco de Blazor |
| **Sin cadena de Node obligada** | `dotnet new`, `dotnet build`, `dotnet run`; LibMan y npm solo si los quieres |
| **Ecosistema integrado** | Identity, SignalR y Entity Framework al mismo nivel que en cualquier aplicación .NET |
| **Pruebas del mismo estilo** | NUnit y bUnit corriendo con el mismo `dotnet test` de siempre |
| **Varias casas, una biblioteca** | La biblioteca de componentes del navegador sirve también para el escritorio |

> ⚠️ **Advertencia:** tampoco es magia. En modo cliente la primera descarga pesa bastante más que una página estática, el catálogo de librerías de interfaces en JavaScript sigue siendo más grande que el de NuGet, y cuando hace falta una pieza concreta del navegador acabas llamándola por el puente de JavaScript del punto 11. Esto se aprende para decidir con criterio, no para fanatizarse.

## 1.7. Blazor frente a Vue y Angular

Antes de Blazor, cualquier interfaz de navegador moderna ya se hacía con tres nombres que te suenan: Vue, Angular y React. Blazor no juega en otra liga: juega en la misma, con una apuesta distinta sobre la mesa.

Steve Sanderson, su autor, lo escribió en 2018: Blazor se inspira en los frameworks de página única más punteros del momento, React, Vue y Angular, y también en pilas de Microsoft como Razor Pages. O sea, el modelo de componentes no lo inventó Microsoft; lo adoptó y lo metió dentro de .NET.

| | Vue | Angular | React | Blazor |
|---|---|---|---|---|
| **Quién lo creó** | Evan You, con la comunidad | Google | Meta (Facebook) | Microsoft |
| **Año** | 2014 | 2010, como AngularJS | 2013 | 2018 |
| **Lenguaje** | JavaScript y TypeScript | TypeScript | JavaScript y TypeScript | C# y Razor |
| **Su componente vive en** | Un fichero `.vue` | Clase y plantilla separadas | Una función con JSX | Un fichero `.razor`, una clase .NET |
| **Dónde corre** | En el navegador | En el navegador | En el navegador | En el servidor, en el navegador o en las dos |
| **Se crea con** | npm y su CLI | npm y su CLI | npm y su CLI | La CLI de .NET, npm solo si quieres |

Qué comparten, que importa si vienes de alguno de ellos:

- **El modelo de componentes**: pantallas hechas de piezas anidadas y reutilizables
- **Plantilla y estado**: lo que se ve depende de datos que cambian
- **Repintado por comparación**: Vue y React comparan su DOM virtual; Blazor compara su árbol de render y solo toca lo que cambió (apartado 1.4)
- **Un enrutador y componentes que se reutilizan**: las tres cosas grandes las llevan los cuatro

Y en qué se diferencia de verdad:

- **Lenguaje y tecnología**: C# y .NET en lugar de JavaScript y TypeScript, con los mismos tipos en cliente y servidor
- **Dónde corre**: es el único de los cuatro que puede no mandar el programa al navegador y dejar la lógica en el servidor
- **Código compartido sin API intermedia**: en modo servidor, la interfaz llama directamente a tus clases de siempre
- **Herramientas**: la CLI de .NET y el IDE de .NET; la cadena de npm se usa si quieres, no porque te obliguen
- **Varias casas con la misma pieza**: navegador, ventana de escritorio híbrido e incluso aplicaciones de dispositivo con la misma biblioteca
- **Menos años de ecosistema**: Vue, Angular y React llevan una década más de librerías y comunidad; lo que no exista, se llama desde el punto 11

📌 **Ejemplo real:** Instagram y Netflix están hechas con React. Los patrones que usan (componente con estado, listas con clave, flujo de datos en un solo sentido) son exactamente los que estás aprendiendo: cambia el lenguaje, el oficio es el mismo.

> ⚠️ **Advertencia:** decir "Blazor sustituye a Vue" es tan cierto como decir que un furgón sustituye a un turismo: depende de qué lleves y por dónde vayas. Las cuatro opciones construyen componentes; lo que se decide aquí es con qué tecnología y en qué casa corre.

> 💡 **Consejo:** la pregunta buena no es "¿Blazor o Vue?", es "¿en qué tecnología está mi equipo y dónde tiene que correr la interfaz?". Si la respuesta es .NET, Blazor te ahorra cambiar de lenguaje, de herramientas y hasta de forma de probar.

### WebAssembly frente a los frameworks de JavaScript

Queda una aclaración de categoría, porque es la que más se atasca: Vue, Angular y React son frameworks de interfaz, y WebAssembly no compite con ellos, está una fila más abajo. Cada cosa ocupa una capa, y las capas se montan unas sobre otras.

| Capa | Un proyecto hecho con Vue | Un cliente Blazor en el navegador |
|---|---|---|
| **Tu aplicación** | Componentes `.vue` | Componentes `.razor` |
| **Framework de interfaz** | Vue | Blazor |
| **Lenguaje** | JavaScript y TypeScript | C# |
| **Motor que lo ejecuta** | El de JavaScript, de siempre en el navegador | El de .NET, escrito en WebAssembly |
| **Qué baja a la primera** | Tu paquete de JavaScript, con Vue incluido | El motor de .NET y tus ensamblados |
| **Lo que se ve con F12** | Ficheros `.js` | `dotnet.native.wasm` y tus `.wasm` |

Vue y Angular construyen lo que se llama aplicación de página única (SPA): un documento que se queda en la pestaña y va cambiando de vista sin recargar. Un cliente Blazor es también una aplicación de página única; la diferencia está en la capa de abajo, el motor que ejecuta su lógica y lo que hay que bajar para ponerla a funcionar.

Los dos recorridos acaban en el mismo sitio: la lógica de la interfaz corriendo en el navegador del usuario. Cambia el lenguaje, cambia el motor y cambia lo que baja; el oficio de componer pantallas con piezas es el mismo.

📌 **Ejemplo real:** Instagram y Figma conviven en la misma pestaña: Instagram corre con React en el motor de JavaScript, Figma mete su motor propio compilado a WebAssembly. Ni el uno se hizo con Vue ni el otro deja de necesitar JavaScript para hablar con la página.

> ⚠️ **Advertencia:** decir "Blazor usa WebAssembly" solo es cierto en modo cliente. La misma aplicación puede quedarse en el servidor y no bajar ni una línea de programa: WebAssembly es la casa del cliente, no la de Blazor.

## 1.8. Buenas prácticas

- **Decisión en papel primero**: dibuja las tres casas y anota el motivo antes de crear el proyecto; un `dotnet new` elegido a la ligera arrastra a todos los compañeros
- **El servidor sigue mandando**: la primera página, los ficheros y los datos salen de él, aunque la lógica corra en el navegador
- **Mira la petición antes que el código**: con **F12** y la pestaña **Network** sabes qué casa corre antes de leer una sola línea
- **Una responsabilidad por componente**: si una pieza hace tres cosas, son tres piezas que se pueden pintar y probar por separado
- **La misma interfaz, un solo código**: cuando haya varias casas, comparte la biblioteca de componentes y deja que cada huésped aporte lo suyo

## 1.9. Reto: arranca el cliente de Funkos y decide dónde corre

> Crea el proyecto del cliente de Funkos, elige arquitectura y comprueba con tus propios ojos quién pinta cada cosa.

### 1.9.1. Contexto

**Paso 0:** en papel, dibuja las tres casas del apartado 1.2 con sus flechas de "qué viaja", elige una para tu cliente y anota el motivo en una frase. Para el resto necesitas el SDK de .NET 10 y la guía de comandos del punto 00.

### 1.9.2. Modelo de datos

| Propiedad | Tipo | Obligatorio |
|-----------|------|:-----------:|
| `id` | int | Sí (autogenerado) |
| `nombre` | string | Sí |
| `categoria` | string | Sí |
| `anio` | int | Sí |
| `precioReferencia` | decimal | Sí |
| `imagen` | string? | No |
| `etiquetas` | List\<string\>? | No |
| `activo` | bool | Sí |
| `esNovedad` | bool | Sí |

### 1.9.3. Almacenamiento

Mientras decides arquitectura, el repositorio va en memoria dentro del propio proyecto: si la casa elegida es el cliente, no hay servidor detrás y la lista vive donde corre el programa.

```csharp
// Repositorio en memoria: en modo cliente no hay servidor detrás
public static class RepositorioFunkos
{
    private static readonly List<Funko> Funkos =
    [
        new() { Id = 1, Nombre = "Spider-Man", Categoria = "Comics", Anio = 2022, PrecioReferencia = 14.99m, Activo = true, EsNovedad = true },
        new() { Id = 2, Nombre = "Master Chief", Categoria = "Videojuegos", Anio = 2021, PrecioReferencia = 12.50m, Activo = true, EsNovedad = false },
        new() { Id = 3, Nombre = "Ryu", Categoria = "Videojuegos", Anio = 2020, PrecioReferencia = 11.00m, Activo = false, EsNovedad = false },
    ];

    public static IReadOnlyList<Funko> ObtenerTodos() => Funkos;
}
```

Rellena la lista con tres figuras de modo que haya una activa y novedad, una activa sin novedad y una dada de baja: te servirá para las pintadas de los próximos puntos.

### 1.9.4. Retos

1. **En papel primero:** con la elección de la fase 0 delante, escribe en el README del proyecto qué casa has elegido y qué viaja por la red en ella
2. Crea la solución y el proyecto con la plantilla `blazor`, poniendo en `-int` el modo que corresponde a tu elección
3. Ejecútalo con `dotnet run --project` y abre la portada que trae la plantilla; comprueba con **F12** que la petición de la página responde **200**
4. En la pestaña **Network**, identifica los dos indicadores del truco del apartado 1.4: la conexión **WS** si la lógica vive en el servidor, o los ficheros `.dll` si vive en el navegador; anota cuál aparece
5. Crea la página `/funkos` con `@page "/funkos"` que pinte tus tres figuras del repositorio en memoria, y comprueba con **F12** que al pulsar un botón de la página no se genera ninguna petición nueva en **Network**
6. Comprueba que la portada sigue respondiendo **200** tras el cambio y que no hay errores en la consola del navegador

**Puntos extra:**

- Repite los pasos 3 y 4 con los otros dos modos de la plantilla y compara en **Network** el tamaño de la primera carga de cada uno
- Monta la lista de figuras como componente en una biblioteca de componentes separada y llámala desde la página

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Componente** | Pieza de interfaz con estado, manejador y plantilla que se repinta sola |
| **Las tres casas** | Servidor, cliente e híbrido: la casa decide lo que viaja y quién paga |
| **Redirección de ejecución** | El servidor devuelve un documento terminado o devuelve un proceso vivo |
| **Ciclo de una petición** | Recibido, renderizado, enviado y vuelta a pintar, en las cuatro fases |
| **Elección** | Se decide por quién paga el coste, con la tabla y el diagrama del apartado 1.5 |
| **Comprobado** | Arquitectura elegida y anotada en el README; la lista se pinta sin peticiones nuevas en **Network**; la portada responde **200** |

**¿Qué viene después?**

En el siguiente punto abrimos el modelo unificado de Blazor: el mismo lenguaje Razor que ya conoces, con las tres casas conviviendo en un solo proyecto y una etiqueta que decide el modo página a página.
