- [18. Optimización del rendimiento de los componentes](#18-optimización-del-rendimiento-de-los-componentes)
  - [18.1. Cuándo se renderiza de más](#181-cuándo-se-renderiza-de-más)
  - [18.2. Listas largas con virtualización](#182-listas-largas-con-virtualización)
  - [18.3. Carga diferida y peso de la descarga](#183-carga-diferida-y-peso-de-la-descarga)
  - [18.4. Compilación avanzada y recorte para el cliente](#184-compilación-avanzada-y-recorte-para-el-cliente)
  - [18.5. Caché de datos y vida en memoria](#185-caché-de-datos-y-vida-en-memoria)
  - [18.6. Buenas prácticas](#186-buenas-prácticas)
  - [18.7. Reto: pon a dieta tu cliente de Funkos](#187-reto-pon-a-dieta-tu-cliente-de-funkos)
    - [18.7.1. Contexto](#1871-contexto)
    - [18.7.2. Medidas de partida](#1872-medidas-de-partida)
    - [18.7.3. Retos](#1873-retos)



# 18. Optimización del rendimiento de los componentes

> 💡 **Punto de partida:** Estás en la lista de mensajes de un chat con tres años de historia y, mientras escribes en el buscador, la pantalla empieza a ir a trompicones. Nada está roto: lo que pasa es que cada tecla está repintando lo que no toca y cargando lo que nadie mira. En este punto aprendes a medir antes de optimizar y a conocer las palancas que tiene Blazor para que la interfaz pese menos y responda más.

En este punto aprenderás a detectar pintadas de más y a cortarlas, a pintar solo lo que cabe con la virtualización, a bajar los ensamblados cuando hacen falta, a quitar peso al programa con poda y AOT, y a decidir qué se guarda, qué se tira y cuándo.

**Objetivos de aprendizaje:**

- Reconocer las causas típicas de renderizados redundantes y sus palancas
- Usar `Virtualize` en listas largas y comprobar lo que deja de pintarse
- Configurar la carga diferida de ensamblados con `LazyAssemblyLoader`
- Explicar qué hace la poda y el AOT en la descarga del cliente
- Decidir la vida en memoria de lo que se guarda en la store

> 📝 **Nota:** seguimos con ProductosApp: las medidas de este punto se hacen sobre sus listados, sus stores y su publicación.

## 18.1. Cuándo se renderiza de más

Antes de tocar nada, la pregunta es qué y cuántas veces se pinta. El motor pinta al terminar cada manejador y en lote (punto 03), así que una buena pantalla pinta poco; la que pinta de más suele ser por una de estas cuatro causas.

| Causa | Cómo se reconoce | Palanca |
|---|---|---|
| Estado que cambia por cada tecla con árbol grande | Pantalla que se resiente al escribir | `@bind:event` con criterio y piezas pequeñas |
| Cascada notificando a todos | Un dato pequeño repinta una rama entera | `IsFixed` si no cambia; store si cambia mucho (punto 12) |
| Cadena padre-hijo repintándose | Dos piezas que se avisan en bucle | Cuidado con los `EventCallback` que mutan lo del otro |
| Estado cambiado fuera de manejador | Pintadas que nadie pidió | Solo en manejadores; `Dispose` de temporizadores |

```mermaid
graph TD
    A["Algo quiere cambiar<br/>la interfaz"] --> B{"¿Quién lo provoca?"}
    B -->|"Manejador de un evento"| C["Pinta al terminar<br/>EN LOTE, bien"]
    B -->|"Temporizador o suscripción"| D["Repintado externo:<br/>cuenta con Dispose"]
    B -->|"OnAfterRender"| E["Bucle de pintadas:<br/>PROHIBIDO"]
    C --> F["Mira cuántas veces<br/>y qué se pinta"]
    D --> F
    F --> G["Corta en la causa,<br/>no en el síntoma"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#2196F3,color:#fff
    style G fill:#4CAF50,color:#fff
```

Cuando una pieza necesita frenar sus pintadas, existe el interruptor `ShouldRender`, que el motor consulta antes de repintar:

```csharp
@code {
    // Freno para ráfagas: mientras esté apagado, la pieza no se repinta
    private bool pintadasPausadas;

    protected override bool ShouldRender() => !pintadasPausadas;

    private void Reanudar()
    {
        pintadasPausadas = false;
        StateHasChanged();   // al soltar el freno, se repinta una vez
    }
}
```

Y recuerda lo de .NET 11: el framework trae métricas y trazas de Blazor para medir sin inventarse instrumentación propia; medir antes de optimizar no es un eslogan, es la única forma de no tocar lo que iba bien.

📌 **Ejemplo real:** Un muro de fotos como el de Instagram: mientras escribes en el buscador, solo la lista de resultados debería repintarse; si al teclear se resienten también la cabecera y el pie, hay una cascada o un estado mal ubicado gritando en medio.

> ⚠️ **Advertencia:** la optimización a ojo es la forma más segura de romper lo que funcionaba: primero la medida (pocas pintadas, poca memoria), después el cambio, y otra vez la medida.

## 18.2. Listas largas con virtualización

La virtualización pinta solo lo que cabe en pantalla (y un poco por encima) y va pidiendo elementos a medida que haces scroll. Mil elementos se convierten en treinta nodos vivos.

```razor
@* El listado grande, con su ventana de pintado *@
<Virtualize Items="productos" Context="p">
    <li>@p.Nombre — @p.Precio.ToString("N2") EUR</li>
</Virtualize>
```

Y cuando los datos no caben en memoria de golpe, se piden por trozos con un proveedor que el componente va consultando:

```csharp
// El proveedor: dame lo que va a salir ahora, y dime cuánto hay en total
private async ValueTask<ItemsProviderResult<Producto>> PedirTrozo(
    ItemsProviderRequest peticion)
{
    var trozo = await repositorio.ObtenerTrozoAsync(
        peticion.Skip, peticion.Count, peticion.CancellationToken);

    return new ItemsProviderResult<Producto>(trozo, total);
}
```

| Con `Virtualize` | Sin `Virtualize` |
|---|---|
| Nodos vivos: los visibles y unos más | Nodos vivos: la lista entera |
| Scroll suave con listas inmensas | El navegador se arrastra con el volumen |
| Los datos llegan por trozos si usas proveedor | Todo se carga de entrada |
| Necesita interactividad para pedir al hacer scroll | Funciona hasta en estático, a su precio |

```mermaid
graph TD
    A["La lista: 500 figuras"] --> B["Virtualize pinta<br/>solo la ventana visible"]
    B --> C["Nodos vivos: unos 30"]
    D["El usuario baja el scroll"] -->|"pide el trozo siguiente"| E["Los nodos de arriba<br/>SE RECICLAN PARA ABAJO"]
    E --> C
    C --> F["El navegador respira<br/>Y EL SCROLL VA SUELTO"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Google Sheets. Una hoja con un millón de celdas no pinta un millón de celdas: pinta las del área visible y va a por las demás mientras bajas. Es el mismo oficio que aquí montas con una línea.

El `Virtualize` tiene, desde .NET 11, un matiz para cuando la lista cambia mientras la miras: el parámetro `AnchorMode` decide qué borde se queda fijo. Con `AnchorMode="Start"` se ancla el borde superior (las filas nuevas aparecen por abajo, sin empujar lo que estabas leyendo); con `End` se ancla el inferior, y los dos se pueden combinar con `|`. Es el mismo gesto de las notificaciones de un chat: el mensaje nuevo entra por el lado que corresponde y no te roba el lugar que ocupabas.

Y si la lista la pinta el servidor y casi nunca cambia, no hace falta recompilarla en cada petición: el componente `CacheView` guarda el resultado ya renderizado de un subárbol en static SSR. `VaryByQuery` dice por qué parámetro se separan las versiones de la caché y `ExpiresAfter` cuánto vive cada una:

```razor
<CacheView VaryByQuery="categoria" ExpiresAfter="TimeSpan.FromMinutes(5)">
    <ListaProductos Categoria="@Categoria" />
</CacheView>
```

Durante cinco minutos, la misma categoría se sirve de la caché en lugar de rehacerse en el servidor; cuando la respuesta no es la que quieres (una actualización inmediata, por ejemplo), `Enabled="false"` apaga la caché para ese render.

> 💡 **Consejo:** la virtualización se aplica a la lista, no a la pantalla: si tu listado lleva encabezados y pies fijos, se virtualiza el cuerpo y lo demás se queda como está.

> 📝 **Nota:** AulaChat no la usa: su lista de mensajes vive de las ráfagas que llegan del servidor, no de un catálogo inmenso. Se enseña aquí porque el momento en que tu listado de figuras crezca de verdad, es la primera palanca que se toca.

## 18.3. Carga diferida y peso de la descarga

La descarga del cliente (punto 8) pesa lo que pesa tu programa entero; la carga diferida viene a decir que no todo hace falta al abrir. En modo WebAssembly se aplica a los ensamblados: se marcan en el proyecto y se bajan cuando el usuario pide la pantalla que los usa.

```xml
<!-- FunkosUi.Client.csproj: estos ensamblados NO bajan al abrir -->
<ItemGroup>
    <BlazorWebAssemblyLazyLoad Include="FunkosUi.Export.wasm" />
</ItemGroup>
```

Y quien decide cuándo bajarlos es el enrutador, en su manejador de navegación, con el servicio `LazyAssemblyLoader` que el propio framework registra:

```razor
@using System.Reflection
@using Microsoft.AspNetCore.Components.WebAssembly.Services
@inject LazyAssemblyLoader AssemblyLoader

<Router AppAssembly="typeof(App).Assembly"
        AdditionalAssemblies="ensambladosCargados"
        OnNavigateAsync="OnNavigateAsync">
    <Navigating>
        <p>Cargando la sección solicitada...</p>
    </Navigating>
    @* ... Found, como siempre ... *@
</Router>

@code {
    private List<Assembly> ensambladosCargados = [];
    private bool exportCargado;

    private async Task OnNavigateAsync(NavigationContext args)
    {
        if (args.Path == "funkos/export" && !exportCargado)
        {
            var nuevos = await AssemblyLoader.LoadAssembliesAsync(
                ["FunkosUi.Export.wasm"]);
            ensambladosCargados.AddRange(nuevos);
            exportCargado = true;
        }
    }
}
```

```mermaid
graph TD
    A["Primera visita<br/>marco + ensamblados base"] --> B["La app arranca<br/>ligera"]
    B --> C{"El usuario pide<br/>la sección pesada"}
    C --> D["OnNavigateAsync baja<br/>el ensamblado diferido"]
    D --> E["AdditionalAssemblies<br/>y el enrutador la pinta"]
    E --> F["Siguientes visitas:<br/>YA CARGADO, sin bajar nada"]

    style A fill:#FF9800,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#607D8B,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#4CAF50,color:#fff
```

Detalles que importan: desde .NET 10 los ensamblados del cliente se empaquetan con extensión `.wasm` (así que el `Include` lleva `.wasm`, no `.dll`), solo aplica a aplicaciones WebAssembly, no se difería el motor base de .NET, y si la navegación cambia mientras cargas, el `CancellationToken` del aviso hay que respetarlo tirando de él.

📌 **Ejemplo real:** Una app con un módulo de informes: quien solo navega por el catálogo nunca paga los megas del generador de PDFs; el día que alguien abre un informe, baja su ensamblado y ya está.

> 💡 **Consejo:** el `<Navigating>` del ejemplo (el mismo del punto 6) es lo que le dice al usuario "ya vuelvo" mientras baja: sin él, la carga diferida parece un cuelgue.

## 18.4. Compilación avanzada y recorte para el cliente

Hay dos palancas de peso en la publicación del cliente: la poda, que quita del programa lo que no se usa; y el AOT, que compila a nativo antes de bajarlo. Ambas se pagan en el otro lado de la balanza.

| Palanca | Qué hace | Se paga en |
|---|---|---|
| **Poda (trimming)** | Quita código que ningún camino alcanza | Reflexión no prevista puede faltar; a veces hay que decirle qué conservar |
| **AOT** (`RunAOTCompilation`) | Compila a nativo: arranca antes y corre más | Tiempo de compilación largo y publicación más pesada en el disco |
| **`WasmStripILAfterAOT`** | Con AOT, tira el código intermedio ya compilado | Nada visible: solo menos peso |

```bash
# Publicación de cliente con AOT, para comparar el peso
dotnet publish -c Release -o pub-aot -p:RunAOTCompilation=true
```

```mermaid
graph LR
    A["Tu publicación<br/>de siempre"] --> B{"¿Se activan<br/>poda y AOT?"}
    B -->|"Lo bueno"| C["Menos peso<br/>y arranque más rápido"]
    B -->|"Lo caro"| D["Horas de compilación<br/>y cuidado con la reflexión"]
    C --> E["Se dejan puestas<br/>SI LOS NÚMEROS COMPENSAN"]
    D --> E

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#2196F3,color:#fff
```

📌 **Ejemplo real:** Un mapa que arranca enseguida en móviles modestos: su equipo publica con AOT porque el usuario nota el arranque, aunque el equipo pague diez minutos de compilación en cada versión.

> ⚠️ **Advertencia:** el AOT y la poda no se activan "por si acaso": se comparan los números (peso, arranque) y se dejan puestas si compensan. Y antes de tocarlos, la publicación normal ya pasa por caché y compresión del punto 8.4, que es donde el grueso se gana.

## 18.5. Caché de datos y vida en memoria

La última palanca es la memoria: qué se queda vivo mientras la aplicación corre y qué se tira a tiempo. La store central es el sitio donde se decide, y su vida tiene que ser consciente.

| Qué | Dónde vive | Cuándo se tira |
|---|---|---|
| Datos que cambian y muchos miran | La store | Si dejan de importar: al cerrar sesión o al salir de la pantalla |
| Derivados (contadores, filtros aplicados) | Calculados al vuelo | No se guardan: se recalculan |
| Datos de la red ya servidos | Caché corta con caducidad | Cuando caducan o al entrar otro usuario |
| Suscripciones y temporizadores | La pieza que los abrió | Sin falta: en `Dispose`, siempre |
| Credenciales y tokens | Memoria lo mínimo | Al salir o al caducar (punto 16) |

```mermaid
graph TD
    A["Entra un dato"] --> B{"¿Qué es?"}
    B -->|"De la aplicación"| C["Vive en la store<br/>y sus piezas cierran en Dispose"]
    B -->|"Derivado"| D["Se calcula al vuelo<br/>NO SE GUARDA"]
    B -->|"De la red"| E["Caché con caducidad<br/>SE TIRA AL CADUCAR"]
    B -->|"Credencial"| F["Lo mínimo<br/>y por poco tiempo"]
    C --> G["Al salir: se limpia<br/>NI UNA SUSCRIPCIÓN HUÉRFANA"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#607D8B,color:#fff
```

📌 **Ejemplo real:** AulaChat. Su store vive como singleton mientras está la pestaña, y cada pantalla desuscribe lo que suscribió: al cerrar, la memoria que queda es la de la store, no la de cien componentes apuntando a ella desde la tumba.

> 💡 **Consejo:** la regla de tres para la memoria: si es derivado, se calcula; si es de la red, caduca; si es de la aplicación, vive en la store con su `Dispose` correspondiente en las piezas.

> ⚠️ **Advertencia:** una suscripción sin `Dispose` o un temporizador olvidado no avisan: solo consumen. Las pruebas del punto 17 y el depurador de memoria son su espejo; el punto de parada en `Dispose` (truco del punto 3) sigue siendo la comprobación más barata.

## 18.6. Buenas prácticas

- **Mide antes y después**: sin número, optimizar es solo cambiar cosas
- **Corta en la causa**: pintadas de más, cascadas anchas o bucles de `EventCallback`
- **Virtualiza lo inmenso**: la lista larga pinta lo visible, no todo
- **Difería lo que no es del primer día**: ensamblados con `BlazorWebAssemblyLazyLoad` y navegación con aviso
- **Poda y AOT con números comparados**: se dejan si compensan, no por costumbre
- **La memoria, con fecha de caducidad**: derivado calculado, red caducada, suscripciones con `Dispose`

## 18.7. Reto: pon a dieta tu cliente de Funkos

> Mide, corta y vuelve a medir: listados que solo pintan lo visible, descarga más ligera y memoria con orden.

### 18.7.1. Contexto

**Paso 0:** en papel, elige la pantalla más pesada de tu cliente y escribe qué vas a medir en ella (nodos, peso, tiempos) antes de tocar una línea. La guía de comandos es la del punto 00.

### 18.7.2. Medidas de partida

| Medida | Cómo se toma | Dónde se anota |
|---|---|---|
| Nodos de una lista grande | **F12** → **Elements**, buscando los `<li>` | README |
| Peso de la primera carga | **F12** → **Network** | README |
| Peso de la publicación | Tamaño de la carpeta de `dotnet publish` | README |
| Pintadas sospechosas | Causas de la tabla del 18.1 | README |

### 18.7.3. Retos

1. **En papel primero:** la pantalla elegida y tu plan de medidas; eso va al README
2. Carga el listado con 500 figuras de mentira y cuenta sus `<li>` con **F12** → **Elements**; aplica `Virtualize` y vuelve a contar: la cifra debe bajar a la ventana visible
3. Busca en tu aplicación una causa de pintado redundante de la tabla del 18.1 (cascada, `EventCallback` en bucle o temporizador sin `Dispose`), arréglala y anota en el README cuál era y cómo la comprobaste
4. Publica la versión normal y anota el peso de la carpeta; vuelve a publicar con `-p:RunAOTCompilation=true` y compara peso y tiempo de compilación en el README
5. Saca una sección accesoria del cliente (un módulo de exportación o de informes) a un ensamblado aparte, márcalo con `BlazorWebAssemblyLazyLoad` y móntalo con `OnNavigateAsync` + `AdditionalAssemblies`; comprueba con **F12** → **Network** que su fichero `.wasm` solo aparece cuando navegas a esa sección, y que `<Navigating>` avisa mientras baja
6. Comprueba que la suscripción de tu store y cualquier temporizador se cierran en `Dispose` con un punto de parada al cambiar de pantalla
7. Comprueba que, tras todos los cambios, la pantalla responde **200**, la consola está sin errores y todos los tests del punto 17 siguen en verde

**Puntos extra:**

- Habilita las métricas y trazas de Blazor de .NET 11 y anota una medida antes y después de tu mejor cambio
- Activa `WasmStripILAfterAOT` junto al AOT y compara el peso con el paso 4

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Medir primero** | Pintadas, nodos y pesos: sin número, no hay optimización |
| **Causas de pintado de más** | Teclas, cascadas anchas, bucles de eventos y estado fuera de manejador |
| **`ShouldRender`** | El freno de pintadas para ráfagas controladas |
| **Virtualización** | La lista pinta solo lo visible y pide datos por trozos |
| **Carga diferida** | `BlazorWebAssemblyLazyLoad` + `LazyAssemblyLoader` en `OnNavigateAsync` |
| **Poda y AOT** | Menos peso contra más tiempo de compilación; se comparan, se miden |
| **Memoria** | Derivado calculado, red caducada, suscripciones con `Dispose` |
| **Comprobado** | Recuento de `<li>` antes y después de `Virtualize`; causa de redundancia encontrada y anotada; pesos publicados comparados; `.wasm` diferido bajando solo en su navegación; `Dispose` con punto de parada; **200**, consola limpia y tests en verde |

**¿Qué viene después?**

En el siguiente punto se cierra el círculo de la calidad: cómo se documenta lo que has construido y cómo se pone en manos del usuario, del navegador a la nube y a la ventana del escritorio.
