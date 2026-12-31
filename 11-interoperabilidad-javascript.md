- [11. Interoperabilidad con JavaScript](#11-interoperabilidad-con-javascript)
  - [11.1. Por qué hace falta hablar con JavaScript](#111-por-qué-hace-falta-hablar-con-javascript)
  - [11.2. De C# a JavaScript con el servicio de interop](#112-de-c-a-javascript-con-el-servicio-de-interop)
  - [11.3. De JavaScript a C# con referencias entre mundos](#113-de-javascript-a-c-con-referencias-entre-mundos)
  - [11.4. Módulos de JavaScript y librerías de terceros](#114-módulos-de-javascript-y-librerías-de-terceros)
  - [11.5. Precauciones: prerender, rendimiento y errores](#115-precauciones-prerender-rendimiento-y-errores)
  - [11.6. Buenas prácticas](#116-buenas-prácticas)
  - [11.7. Reto: conecta tu cliente de Funkos con el navegador](#117-reto-conecta-tu-cliente-de-funkos-con-el-navegador)
    - [11.7.1. Contexto](#1171-contexto)
    - [11.7.2. Mapa de puentes](#1172-mapa-de-puentes)
    - [11.7.3. Retos](#1173-retos)



# 11. Interoperabilidad con JavaScript

> 💡 **Punto de partida:** Estás mirando un artículo de una revista con su editor de texto enriquecido: negritas, enlaces, pegar desde el Word. Ese editor lleva una década escrito en JavaScript y no va a reescribirse en C# ni por lo más sagrado. Tu aplicación también se va a cruzar con piezas así: un mapa, un gráfico, un editor, una llamada a una API del navegador. La pregunta de este punto no es si vas a escribir JavaScript, es cómo se habla desde C# con él sin perder el control.

En este punto aprenderás por qué el JavaScript sigue siendo necesario, a llamar al navegador desde tu componente con `IJSRuntime`, a que el navegador te llame a ti con `[JSInvokable]`, a traer librerías como módulos ES y a esquivar los problemas de prerender, rendimiento y errores en la frontera entre los dos mundos.

**Objetivos de aprendizaje:**

- Invocar funciones del navegador desde un componente y usar su respuesta en C#
- Exponer métodos de tu componente a JavaScript con `[JSInvokable]` y `DotNetObjectReference`
- Importar módulos ES de JavaScript y repartir librerías dentro de ellos
- Reconocer cuándo la interop no está disponible (prerender) y cómo pedirla al volver a pintar
- Traducir un error de JavaScript en un error de tu interfaz, no en una pantalla muda

> 📝 **Nota:** seguimos con ProductosApp: los puentes de este punto llevan sus avisos, su desplazamiento de listas y su llamada a las APIs del navegador.

## 11.1. Por qué hace falta hablar con JavaScript

Blazor cubre la interfaz de tu aplicación entera, pero no el navegador: hay cosas que solo sabe hacer JavaScript. El oficio de este punto es decidir cuándo conviene pedírselas y cuándo no hace falta ni mirar.

| El navegador solo hace esto en JavaScript | Ejemplo |
|---|---|
| APIs del dispositivo y del sistema | Portapapeles, geolocalización, permisos |
| Widgets de terceros con años de historia | Editores de texto enriquecido, mapas, gráficos |
| Gestos y detalles del DOM | Arrastrar, recortar, imprimir, redimensionar |
| Librerías del ecosistema del frontend | Lo que instales con LibMan o npm |

```mermaid
graph LR
    A["Tu aplicación<br/>C#, estado y reglas"] -->|"InvokeAsync<br/>InvokeVoidAsync"| B["La frontera<br/>el puente de interop"]
    B -->|"el navegador ejecuta"| C["El navegador<br/>DOM, APIs y widgets"]
    C -->|"invokeMethodAsync<br/>con JSInvokable"| B
    B -->|"el resultado vuelve"| A

    style A fill:#2196F3,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#FF9800,color:#fff
```

📌 **Ejemplo real:** AulaChat. La lista de mensajes baja sola al último mensaje y el campo recupera el foco tras cada acción: esas dos rutinas son funciones de JavaScript (`abajo`, `enfocar`, `recuperarScroll`) que su componente llama desde C#, porque hacer scroll y mover foco desde cero en C# sería inventar la rueda.

> 💡 **Consejo:** la interop es la frontera de tu aplicación. Úsala para lo que el navegador hace mejor y deja dentro de C# lo que es tuyo: reglas de negocio, validación y estado. Si estás llamando a JavaScript para calcular el precio de un producto, algo va mal en el diseño.

> ⚠️ **Advertencia:** cada llamada cruza una frontera: se serializa, viaja y vuelve. Diez llamadas por cada tecla tecleada no es interop, es una autovía; la interop se hace por gestos, no por letra.

## 11.2. De C# a JavaScript con el servicio de interop

El servicio `IJSRuntime` es el teléfono de las dos direcciones. Lo inyectas como cualquier otro servicio, y con él llamas a funciones que viven en el navegador: `InvokeVoidAsync` cuando no esperas nada de vuelta, y `InvokeAsync<T>` cuando sí.

```razor
@* El componente que llama al navegador *@
@inject IJSRuntime JS

<button @onclick="CopiarEnlace">Copiar enlace del producto</button>

<p>@estado</p>

@code {
    private string estado = "";

    private async Task CopiarEnlace()
    {
        // La función vive en wwwroot/js/tienda.js y devuelve la confirmación
        var resultado = await JS.InvokeAsync<string>("copiarAlPortapapeles", Enlace);
        estado = resultado == "ok" ? "Enlace copiado" : "El navegador no ha dejado copiar";
    }

    private string Enlace => $"tienda.com/productos/{Id}";
}
```

```javascript
// wwwroot/tienda.js, cargado en index.html antes de blazor.webassembly.js
window.copiarAlPortapapeles = async (texto) => {
    try {
        await navigator.clipboard.writeText(texto);
        return "ok";
    } catch {
        return "error";
    }
};
```

El patrón es siempre el mismo: una función con nombre claro en el navegador, la llamada desde C# con sus argumentos y su tipo de vuelta, y la respuesta tratada como lo que es, un dato que puede fallar.

```mermaid
sequenceDiagram
    participant C as Tu componente (C#)
    participant R as IJSRuntime
    participant J as El navegador (JavaScript)

    C->>R: InvokeAsync string("copiarAlPortapapeles", enlace)
    R->>J: Ejecuta la función con los argumentos
    J-->>R: Devuelve "ok" o "error"
    R-->>C: El resultado, ya como string en C#
    Note over C: Si el navegador falla, ahí está tu aviso
```

📌 **Ejemplo real:** Cualquier web con el botón "Copiar enlace": el navegador expone `navigator.clipboard`, tu componente lo pide con una línea y el usuario ve el "¡copiado!" que tú pintaste con C#.

> 📝 **Nota:** Desde .NET 10 se amplía el teléfono: además de llamar funciones, puedes crear objetos de JavaScript (`InvokeConstructorAsync`) y leer o escribir sus propiedades (`GetValueAsync` y `SetValueAsync`) sin montar funciones intermedias para todo.

> 🔧 **Truco:** si la llamada devuelve un objeto, declara en C# la interfaz que lo describe y pide `IJSObjectReference` o `InvokeAsync<T>` con ella: el objeto sigue viviendo en JavaScript y tú trabajas con su sombra tipada.

## 11.3. De JavaScript a C# con referencias entre mundos

La vuelta necesita dos piezas: un método de tu componente marcado con `[JSInvokable]` y una referencia de tu componente en el lado de JavaScript, el `DotNetObjectReference`. Sin la referencia, JavaScript no sabe a qué componente llamar.

```razor
@* El componente que se deja llamar desde JavaScript *@
@inject IJSRuntime JS

@implements IAsyncDisposable

<button id="btn-aviso">Púlsame desde el navegador</button>

@code {
    private DotNetObjectReference<ContadorAviso>? referencia;

    // OnAfterRenderAsync, no OnAfterRender: el que puede esperar es Async,
    // y aquí hay que esperar a que el navegador ejecute la preparación
    // (OnAfterRender existe, pero es el que no devuelve Task)
    protected override async Task OnAfterRenderAsync(bool primerPintado)
    {
        if (primerPintado)
        {
            // La interop con el DOM solo es segura después del primer pintado
            referencia = DotNetObjectReference.Create(this);
            await JS.InvokeVoidAsync("prepararBoton", referencia);
        }
    }

    // JavaScript llega hasta aquí con invokeMethodAsync
    [JSInvokable]
    public void MarcarVisto()
    {
        visto = true;
    }

    public ValueTask DisposeAsync()
    {
        // La referencia se libera con su Dispose: invalida el puente para que
        // JavaScript ya no encuentre esta pieza. Si además el navegador puso
        // listeners sobre el DOM, hay que quitarlos con una función de
        // JavaScript propia, porque este Dispose no llega hasta ahí
        referencia?.Dispose();
        return ValueTask.CompletedTask;
    }
}
```

```javascript
// El lado del navegador que llama a C#
window.prepararBoton = (helper) => {
    document.getElementById("btn-aviso").addEventListener("click", () => {
        helper.invokeMethodAsync("MarcarVisto");
    });
};
```

```mermaid
graph LR
    A["Un evento del navegador<br/>clic, tecla, temporizador"] --> B["dotNetHelper.invokeMethodAsync<br/>(llamada)"]
    B --> C["Tu método [JSInvokable]<br/>en C#"]
    C --> D["Cambia el estado<br/>y la pieza se repinta"]
    E["DotNetObjectReference<br/>el puente invertido"] -.->|"sin él,<br/>JavaScript no te encuentra"| B

    style A fill:#FF9800,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#607D8B,color:#fff
```

📌 **Ejemplo real:** Un editor de texto embebido (el del artículo del punto de partida): cuando el usuario pulsa "negrita", el editor avisa a tu componente con `[JSInvokable]` y tu componente actualiza su estado y su vista. El editor manda el gesto; tú, el significado.

> ⚠️ **Advertencia:** la referencia se crea una vez y se libera al desmontar. Olvidar liberar la referencia en el `DisposeAsync` de la pieza es la fuga clásica de esta frontera: JavaScript se queda apuntando a una pieza que ya no existe.

> 💡 **Consejo:** nombra los métodos `[JSInvokable]` como acciones (`MarcarVisto`, `ActualizarPosicion`), no como consultas: si JavaScript necesita leer datos, devuélvelos con `InvokeAsync<T>` desde C#, no expongas propiedades sueltas.

## 11.4. Módulos de JavaScript y librerías de terceros

Hay dos formas de meter JavaScript en tu proyecto. La clásica: un fichero con funciones globales, que es lo que hace AulaChat con su `wwwroot/js/aulachat.js`. La moderna: un módulo ES que se importa cuando hace falta y muere con la página, sin ensuciar el espacio de nombres global.

```javascript
// wwwroot/js/mensajes.js: un módulo ES, sin variables globales
export function bajarAlFondo(elemento) {
    elemento.scrollTop = elemento.scrollHeight;
}

export function parpadear(elemento) {
    elemento.classList.add("destacado");
    setTimeout(() => elemento.classList.remove("destacado"), 1200);
}
```

```razor
@* El componente que importa el módulo *@
@inject IJSRuntime JS
@implements IAsyncDisposable

@code {
    private IJSObjectReference? modulo;

    protected override async Task OnAfterRenderAsync(bool primerPintado)
    {
        if (primerPintado)
        {
            modulo = await JS.InvokeAsync<IJSObjectReference>(
                "import", "./js/mensajes.js");
            await modulo.InvokeVoidAsync("bajarAlFondo", lista);
        }
    }

    public async ValueTask DisposeAsync()
    {
        if (modulo is not null)
        {
            await modulo.DisposeAsync();
        }
    }
}
```

Para las librerías de terceros (el mapa, el editor, el gráfico), el recorrido es el del punto 00: se descargan con LibMan o npm, se cargan en el HTML y desde C# se les llama o se les monta una pieza en el DOM.

| Forma | Cuándo | Ejemplo |
|---|---|---|
| Función global en un fichero | Pocas funciones de tu casa | El scroll de AulaChat |
| Módulo ES con `import` | Varias funciones, sin ensuciar el global | Tus utilidades de interfaz |
| Librería de terceros | Un widget con vida propia | Mapa, editor, gráfico |

```mermaid
graph TD
    A["El componente arranca"] --> B["OnAfterRenderAsync con primerPintado"]
    B --> C["Importa el módulo ES<br/>./js/mensajes.js"]
    C --> D["Las funciones se exponen con export"]
    D --> E["C# les llama por su nombre"]
    E --> F["Al desmontar<br/>modulo.DisposeAsync()"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#f44336,color:#fff
```

📌 **Ejemplo real:** El mapa de cualquier web de inmobiliarias: la librería se descarga con LibMan, se monta un `<div>` y desde C# le pides que centre la vista cuando cambia el filtro. La librería no entiende de tu dominio; tú no reescribes mapas.

> 💡 **Consejo:** importa el módulo en `OnAfterRenderAsync` con `primerPintado` y guárdalo en un campo: pedirlo en cada pintada es como bajar la librería cada vez que refrescas.

## 11.5. Precauciones: prerender, rendimiento y errores

La frontera tiene tres trampas conocidas, y todas se ven venir.

**Prerender.** Durante el primer pintado en el servidor no hay navegador, así que no hay JavaScript que llamar. Toda la interop con el DOM va después, en `OnAfterRenderAsync` y comprobando `primerPintado`, como en los ejemplos anteriores.

```mermaid
graph TD
    A["Primer pintado<br/>en el servidor"] --> B{"¿Hay navegador ya?"}
    B -->|"No: es el prerender"| C["No hay navegador<br/>NI JAVASCRIPT QUE LLAMAR"]
    B -->|"Sí: ya está el navegador"| D["OnAfterRenderAsync(true)<br/>AQUÍ SÍ"]
    C --> D
    D --> E["Referencias y módulos<br/>se crean aquí"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#f44336,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#2196F3,color:#fff
```

**Rendimiento.** Cada llamada serializa argumentos y espera una respuesta. Para eventos del navegador que van a martillo (el arrastre de un editor, por ejemplo), JavaScript resuelve ahí y te avisa al final de la gesta, no a cada paso.

**Errores.** Si la función no existe o el módulo no carga, llega `JSException`. Cógela y conviértela en algo que el usuario entienda:

```csharp
try
{
    await JS.InvokeVoidAsync("funcionQuePuedeFaltar");
}
catch (JSException)
{
    // El navegador no ha podido: la interfaz sigue viva con un aviso
    aviso = "Esta función no está disponible en tu navegador";
}
```

| Trampa | Cómo se ve | Arreglo |
|---|---|---|
| Interop en prerender | `JSException` en el primer pintado | `OnAfterRenderAsync` con `primerPintado` |
| Llamada a función inexistente | `JSException` al ejecutar | Nombre revisado y carga del fichero en el HTML |
| Referencia sin liberar | Fuga de memoria al cambiar de pantalla | `DisposeAsync` con su `Dispose` |
| Llamadas por tecla | El navegador se ahoga en llamadas | Avisa al final de la gesta, no por paso |

📌 **Ejemplo real:** La demo del blog del punto de partida (el editor enriquecido): si el script del editor no llega a cargar, la página no se cae: se ve el aviso y el resto de la tienda sigue funcionando. Ese es el trato que le debes a tu frontera.

> 📝 **Nota:** el mapa de comprobación es el de siempre: con **F12** en la consola verás los errores de JavaScript que tu C# no ve, y en **Sources** puedes abrir el fichero que estás llamando para comprobar que la función existe con ese nombre exacto.

## 11.6. Buenas prácticas

- **La frontera, en los bordes**: interop para lo del navegador; reglas de negocio y estado, en C#
- **Un nombre claro por llamada**: función global o módulo con intención, no `foo()`
- **`OnAfterRenderAsync` con `primerPintado`**: para todo lo que toque el DOM
- **Referencias que se liberan**: el `DotNetObjectReference` con su `Dispose` y el `IJSObjectReference` con su `DisposeAsync`
- **Error de JS, aviso de interfaz**: `JSException` cogida y traducida, nunca silenciada
- **Llamadas por gesto, no por tecla**: JavaScript resuelve al detalle y te avisa al final

## 11.7. Reto: conecta tu cliente de Funkos con el navegador

> Cruza la frontera en las dos direcciones: tu componente pide cosas al navegador y el navegador avisa a tu componente, con sus módulos y sus precauciones.

### 11.7.1. Contexto

**Paso 0:** en papel, dibuja tus dos puentes: qué llamada hace de C# a JavaScript y qué aviso hace de JavaScript a C#, y para qué sirve cada una. La plantilla es la del punto 00 y el guión va en `wwwroot`.

### 11.7.2. Mapa de puentes

| Puente | Dirección | Para qué | Dónde se comprueba |
|---|---|---|---|
| Copiar enlace de la ficha | C# → JS | `navigator.clipboard` | El portapapeles tiene el enlace |
| Aviso de salida con confirmación | JS → C# | Antes de cerrar la pestaña | Confirmación del navegador |
| Utilidades en módulo | C# → JS | Módulo ES con dos funciones | Consola sin errores |

### 11.7.3. Retos

1. **En papel primero:** termina el mapa de puentes y pégalo en el README del proyecto
2. Escribe en `wwwroot` un fichero con `copiarAlPortapapeles(texto)` usando `navigator.clipboard`; cárgalo en el HTML y llámalo con `IJSRuntime` desde la ficha de una figura
3. Comprueba con **F12** que al pulsar el botón aparece el aviso de tu componente y que el enlace está en el portapapeles; y que con la consola abierta no hay errores de JavaScript
4. Monta el puente inverso: un botón del DOM con `addEventListener` que llame con `invokeMethodAsync` a tu método `[JSInvokable]`; comprueba que al pulsarlo la pieza se repinta sin recargar
5. Crea tu referencia `DotNetObjectReference` en `OnAfterRenderAsync(primerPintado)` y libérala en `DisposeAsync`; comprueba con un punto de parada que el método se desmonta al salir de la pantalla
6. Convierte el fichero global en módulo ES (`export` + `import`) y comprueba que las llamadas siguen funcionando desde el módulo importado
7. Escribe una llamada a una función que no existe y comprueba que tu `JSException` se traduce en el aviso de interfaz y no en una pantalla muda

**Puntos extra:**

- Añade una confirmación de salida (`beforeunload`) que avise a C# antes de irse y que se limpie al desmontar
- Si tienes librería de terceros en el proyecto (mapa o editor), centraliza sus llamadas en un módulo propio y comprueba que el componente solo habla con tu módulo

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Frontera** | JavaScript para lo del navegador; C# para lo tuyo; la interop, en los bordes |
| **`IJSRuntime`** | `InvokeAsync<T>` e `InvokeVoidAsync` de C# a JavaScript |
| **Vuelta** | `[JSInvokable]` + `DotNetObjectReference`, liberado en el desmontaje |
| **Módulos ES** | `import` desde `OnAfterRenderAsync`, sin ensuciar el espacio global |
| **Precauciones** | Sin interop en prerender; llamadas por gesto; `JSException` traducida a aviso |
| **Comprobado** | Enlace copiado al portapapeles; `[JSInvokable]` repintando sin recarga; referencia liberada en `DisposeAsync`; módulo importado; error de JS visible como aviso; consola limpia |

**¿Qué viene después?**

En el siguiente punto la conversación crece: cómo llevan los datos componentes que no son padre ni hijo, y por qué acaba imponiéndose una store central que manda sobre toda la interfaz.
