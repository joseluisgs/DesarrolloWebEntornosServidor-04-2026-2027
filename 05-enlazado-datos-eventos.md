- [5. Enlazado de datos y eventos: modificación dinámica de la interfaz](#5-enlazado-de-datos-y-eventos-modificación-dinámica-de-la-interfaz)
  - [5.1. Enlazado en un sentido y en dos sentidos](#51-enlazado-en-un-sentido-y-en-dos-sentidos)
  - [5.2. Eventos del navegador y sus manejadores](#52-eventos-del-navegador-y-sus-manejadores)
  - [5.3. Modificación dinámica de la estructura](#53-modificación-dinámica-de-la-estructura)
  - [5.4. Expresiones C# en la plantilla](#54-expresiones-c-en-la-plantilla)
  - [5.5. Buenas prácticas](#55-buenas-prácticas)
  - [5.6. Reto: busca y etiqueta en vivo tus figuras de Funkos](#56-reto-busca-y-etiqueta-en-vivo-tus-figuras-de-funkos)
    - [5.6.1. Contexto](#561-contexto)
    - [5.6.2. Modelo de datos](#562-modelo-de-datos)
    - [5.6.3. Retos](#563-retos)



# 5. Enlazado de datos y eventos: modificación dinámica de la interfaz

> 💡 **Punto de partida:** Escribes en el buscador de YouTube y el listado se afina con cada letra, sin que salgas del campo ni esperes a pulsar nada. Ese "mientras escribes, ya cambia" es la pantalla de la que vive esta unidad: los datos se escriben en el campo y la lista reacciona a su lado. En este punto aprendes los tres mecanismos que hacen eso posible: el enlazado de datos, los eventos del navegador y la estructura que entra y sale del DOM.

En este punto aprenderás a enlazar datos en un sentido y en dos, a manejar los eventos del navegador con sus argumentos, a cambiar la estructura de la pantalla añadiendo y quitando piezas, y a calcular dentro de la plantilla sin salir de ella.

**Objetivos de aprendizaje:**

- Distinguir el enlazado de lectura del enlazado en dos sentidos y elegir su evento
- Manejar clic, escritura y teclado con sus argumentos de evento
- Modificar la estructura de la pantalla con `@if` y `@foreach` sin perder el estado
- Escribir expresiones C# cortas en la plantilla y saber cuándo sacarlas de ahí
- Reconocer cuándo un campo enlazado necesita validación, que es el punto 10

> 📝 **Nota:** seguimos con ProductosApp: el buscador, los filtros y las etiquetas de este punto trabajan sobre la misma lista de productos del catálogo.

## 5.1. Enlazado en un sentido y en dos sentidos

Enlazar es conectar un dato de C# con la vista. En un solo sentido, el dato manda y la vista lo refleja: si cambia el dato, cambia lo que se ve. En dos sentidos, la corriente vuelve: lo que se teclea en el campo acaba en el dato, sin escribir un manejador a mano. La pregunta de este punto es cuándo vuelve la corriente: ¿al terminar de teclear o al salir del campo?

```razor
@* Un solo sentido: el dato manda, la vista refleja *@
<input value="@nombre" />

@* Dos sentidos: lo que se teclea se queda en el dato *@
<input @bind="nombre" />
```

Por debajo, `@bind` hace dos cosas: pone el valor actual en el campo y lo actualiza cuando el navegador dispara su evento de cambio. Por eso el enlazado no es magia: es el enlazado de lectura más un manejador que escribe de vuelta.

| Escritura | Qué hace | Cuándo usarla |
|---|---|---|
| `@bind="texto"` | Escribe y actualiza al cambiar el campo | El valor normal de un formulario |
| `@bind="texto" @bind:event="oninput"` | Actualiza en cada tecla | Filtrado en vivo, como el buscador |
| `@bind="texto" @bind:after="Avisar"` | Actualiza y después llama a tu método | Cuando un cambio debe arrastrar otra cosa |
| `@bind="fecha" @bind:format="yyyy-MM-dd"` | Escribe con el formato que le digas | Fechas y valores con formato propio |

```mermaid
graph LR
    A["El dato en C#"] -->|"@bind lo escribe<br/>en la vista"| B["El campo en pantalla"]
    B -->|"al cambiar,<br/>vuelve a escribir"| A
    A -->|"cambia el dato"| C["La pieza se repinta"]
    C --> B

    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** YouTube. El texto del buscador está enlazado con el listado de sugerencias y lo hace entrar en acción en cada tecla: ese es el `@bind` con `oninput`, no un campo que espera a que pulses Enter.

> ⚠️ **Advertencia:** sin `@bind:event="oninput"`, el dato se actualiza en el evento de cambio del navegador, que llega al salir del campo. Muchos "no me filtra mientras escribo" acaban aquí: el dato solo se entera cuando ya te has ido del campo.

> 💡 **Consejo:** enlazar no es validar. `@bind` guarda lo que sea que llegue del campo; decidir si eso es válido o no es labor del punto 10, que es donde se separa lo que el usuario teclea de lo que la aplicación acepta.

## 5.2. Eventos del navegador y sus manejadores

Detrás de cada `@on...` hay un evento real del navegador y un método tuyo al otro lado. El tipo de argumento que recibe el manejador depende del evento: el ratón manda sus coordenadas, el teclado manda la tecla y el cambio manda el valor nuevo.

```razor
@* Manejadores con sus argumentos *@
<button @onclick="Contar">Pulsaciones: @pulsaciones</button>

<input @oninput="Tecleando" value="@texto" />

<input @onkeydown="TecleandoTecla" placeholder="Pulsa Intro para añadir" />

@code {
    private int pulsaciones;
    private string texto = "";
    private string ultimaTecla = "";

    private void Contar() => pulsaciones++;

    private void Tecleando(ChangeEventArgs e)
        => texto = e.Value?.ToString() ?? "";

    private void TecleandoTecla(KeyboardEventArgs e)
        => ultimaTecla = e.Key is "Enter" ? "Intro" : e.Code;
}
```

Este ejemplo escribe a mano lo que el `@bind` del apartado anterior hace solo: sirve para que veas el mecanismo, no para que lo prefieras. Cuando el manejador espera algo lento (una red, un fichero), se declara asíncrono y devuelve `Task`, y en la plantilla se enlaza igual que un método normal.

```csharp
// El manejador que espera: devuelve Task y se marca async
private async Task Guardar()
{
    await Repositorio.GuardarAsync(borrador);
    ultimoGuardado = DateTime.Now;
}
```

La plantilla no distingue: `<button @onclick="Guardar">Guardar</button>` funciona igual con un `void` que con un `Task`.

```mermaid
graph LR
    A["Tecleas una letra"] --> B["@oninput<br/>en cada tecla"]
    A --> C["@onchange<br/>al salir del campo"]
    B --> D["Tu manejador C#<br/>cambia el estado"]
    C --> D
    D --> E["La pieza se repinta"]

    style A fill:#607D8B,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#f44336,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#FF9800,color:#fff
```

| Evento | Argumento | Para qué |
|---|---|---|
| `@onclick` | `MouseEventArgs` | Clics de botones y zonas |
| `@oninput` | `ChangeEventArgs` | Reacción en cada tecla |
| `@onchange` | `ChangeEventArgs` | Cuando el campo confirma el valor |
| `@onkeydown` | `KeyboardEventArgs` | Teclas, incluido Intro |
| `@onfocus` / `@onblur` | `FocusEventArgs` | Entrar y salir de un campo |

📌 **Ejemplo real:** Spotify. La barra de volumen reacciona mientras arrastras porque su campo escucha el evento de escritura continua; si escuchara el de cambio, el volumen se movería solo cuando soltases.

> 📝 **Nota:** los nombres de evento son los del navegador: si en JavaScript existe `onkeydown`, aquí es `@onkeydown`. El arroba es la única diferencia, y el tipo del argumento te lo dice el editor.

> 💡 **Consejo:** si el manejador hace dos cosas distintas, probablemente son dos manejadores: el nombre del evento debe decir qué pasa, no cómo se hace.

## 5.3. Modificación dinámica de la estructura

Enlazar cambia valores; a veces hay que cambiar la propia pantalla: que aparezca un aviso, que desaparezca una fila, que un listado crezca. ¿Y repinta el navegador la página entera cuando eso pasa? No: en un componente, la estructura se modifica con las mismas estructuras de control de siempre, `@if` decide qué trozos existen y `@foreach` cuántas copias.

```razor
@* Estructura que crece y mengua con los datos *@
<input @bind="nuevaEtiqueta" @bind:event="oninput"
       @onkeydown="TeclearEtiqueta" />

<button @onclick="Anadir">Añadir etiqueta</button>

<ul>
    @foreach (var e in etiquetas)
    {
        <li @key="e">
            @e <button @onclick="() => Quitar(e)">Quitar</button>
        </li>
    }
</ul>

@if (etiquetas.Count == 0)
{
    <p>No hay etiquetas todavía.</p>
}

@code {
    private List<string> etiquetas = [];
    private string nuevaEtiqueta = "";

    private void Anadir()
    {
        if (!string.IsNullOrWhiteSpace(nuevaEtiqueta))
        {
            etiquetas.Add(nuevaEtiqueta.Trim());
            nuevaEtiqueta = "";
        }
    }

    private void Quitar(string etiqueta) => etiquetas.Remove(etiqueta);

    private void TeclearEtiqueta(KeyboardEventArgs e)
    {
        if (e.Key is "Enter") Anadir();
    }
}
```

Blazor compara el árbol anterior con el nuevo y solo añade o quita lo que cambió: la fila nueva entra, la quitada sale, y el resto ni se entera. Y como viste en el punto 04, esta lista pide `@key` para que el estado de cada fila se quede pegado a su elemento.

```mermaid
graph TD
    A["Los datos cambian<br/>añadir o quitar etiquetas"] --> B{"La plantilla<br/>tiene @if y @foreach"}
    B --> C["El árbol nuevo<br/>tiene más o menos nodos"]
    C --> D["Blazor añade o quita<br/>SOLO LO QUE FALTA"]
    D --> E["El resto de la pantalla<br/>no se toca"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#607D8B,color:#fff
```

📌 **Ejemplo real:** Amazon. Cuando quitas una línea de la cesta, la tabla se contrae y el contador de artículos baja sin recargar: la estructura de la tabla es la lista de artículos, y al cambiar la lista, cambia la tabla.

> ⚠️ **Advertencia:** quita elementos por su identidad, no por su posición. Si guardas el índice y el usuario reordena la lista antes de que pulses, quitarás la fila equivocada: pásale la referencia al elemento y déjalo a `List.Remove`.

> 💡 **Consejo:** la estructura es una función de los datos. Si tienes un `@if` para cada combinación de estados, casi seguro que te falta un dato que resuma los casos.

## 5.4. Expresiones C# en la plantilla

Dentro de la plantilla no solo se escriben valores: se puede calcular. Una expresión se evalúa en cada pintada, con los datos actuales de la pieza, y su resultado es lo que llega al marcado. ¿Y hasta dónde se puede calcular aquí? Hasta donde quepa en una línea; lo que crece, se sube a `@code`, que es lo que dice el final del apartado.

```razor
@* Expresiones que se resuelven en cada pintada *@
<p>
    Total: @cesta.Sum(l => l.Precio * l.Cantidad).ToString("N2") EUR
    (@cesta.Sum(l => l.Cantidad) artículos)
</p>

<span class="badge @(visibles.Count > 0 ? "activa" : "vacia")">
    @visibles.Count de @productos.Count
</span>

<p>@(soloNovedades ? "Enseñando novedades" : "Enseñando todo")</p>
```

La regla para no perderse es de extensión: lo que cabe en una línea se queda en la plantilla; lo que crece, se sube a una propiedad computada del bloque `@code`, que se recalcula igual y se lee mejor.

| Cabe en la plantilla | Mejor fuera, en `@code` o en un servicio |
|---|---|
| Leer un valor o una propiedad | Consultas largas con varias fuentes |
| Formatear con `ToString` | Lógica de negocio con reglas |
| Un ternario corto | Todo lo que necesita una prueba unitaria |
| Un `Sum` o `Count` pequeño | Cálculos que se repiten en varios sitios |

📌 **Ejemplo real:** Netflix. La numeración de la fila "Top 10" es una expresión que se calcula al pintar cada ficha: la posición sale de la lista, no viene escrita en ningún sitio.

> ⚠️ **Advertencia:** una expresión en la plantilla se evalúa en cada pintada: si hace una consulta pesada o una llamada a la red, la hará todas las veces que la pieza se repinte. En la plantilla solo se calcula, no se trabaja.

> 💡 **Consejo:** si una expresión te sale con dos llaves y una condición, ya es una propiedad con nombre: ponla en `@code` y la plantilla se agradece.

## 5.5. Buenas prácticas

- **Lectura con expresión, escritura con `@bind`**: lo que solo se ve, se calcula; lo que el usuario rellena, se enlaza
- **Un solo dueño de cada dato**: el campo enlaza con la propiedad de quien decide, no con una copia
- **`oninput` cuando haga falta letra a letra**: si el filtrado espera al cambio, el usuario cree que no va
- **Listas con `@key` y quitar por referencia**: la estructura cambia, el estado debe quedarse con su elemento
- **Expresiones cortas**: más de dos líneas en la plantilla, propiedad computada en `@code`
- **Enlazar no es validar**: lo que entra por un campo, se verifica en el punto 10

## 5.6. Reto: busca y etiqueta en vivo tus figuras de Funkos

> Monta un buscador que afine con cada tecla, un listado que crezca y mengue con etiquetas y los cálculos del catálogo escritos en la propia plantilla, y comprueba que nada de eso dispara una recarga.

### 5.6.1. Contexto

**Paso 0:** en papel, dibuja la pantalla de búsqueda: el campo, el listado de resultados, el contador y la zona de etiquetas; anota al lado de cada zona qué dato se enlaza y qué evento la mueve. La fuente sigue siendo el repositorio en memoria del punto 01.

### 5.6.2. Modelo de datos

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

### 5.6.3. Retos

1. **En papel primero:** termina el dibujo de la pantalla con sus enlaces de dato y sus eventos; eso es lo que se lleva al README
2. Crea en la página `/funkos` un campo de búsqueda con `@bind` y `@bind:event="oninput"` que filtre el listado mientras se teclea; comprueba con **F12** que con cada tecla no se genera ninguna petición de documento nueva
3. Quita un momento `@bind:event="oninput"` y comprueba que el filtrado se queda esperando a salir del campo; devuélvelo y anota la diferencia en el README
4. Añade un `select` de categoría con `@bind` a secas, para que actualice en su evento de cambio, y comprueba que el listado reacciona al elegir
5. Monta la zona de etiquetas del apartado 5.3 con su `@key`, su botón de quitar por referencia y la aparición del mensaje vacío con `@if`; añade un `@onkeydown` que añada con la tecla Intro
6. Escribe en la plantilla el contador `N de M figuras` y el total del precio de las figuras visibles con expresiones `@` y `Sum`; comprueba que cambian solos al filtrar
7. Comprueba que la página responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Usa `@bind:after` en el campo de búsqueda para escribir en la consola del navegador cada vez que el texto se actualice
- Saca a una propiedad computada la expresión más larga que hayas escrito y comprueba que la plantilla sigue pintando lo mismo

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Enlazado de lectura** | El dato manda y la vista lo refleja con una expresión |
| **`@bind`** | Los dos sentidos: escribe el campo y actualiza el dato, con su evento configurable |
| **Eventos** | `@onclick`, `@oninput`, `@onkeydown` con sus argumentos y manejadores asíncronos |
| **Estructura dinámica** | `@if` y `@foreach` añaden y quitan del DOM comparando árboles, con `@key` |
| **Expresiones** | Se calculan en cada pintada; lo que crece, sube a `@code` |
| **Comprobado** | Buscador que afina con cada tecla sin peticiones; `select` con su cambio; etiquetas que entran y salen con Intro; contador `N de M` vivo; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto la pantalla gana direcciones: cómo una plantilla se convierte en una página con ruta, quién decide qué componente se pinta y cómo se navega sin recargar.
