- [4. Componentes reutilizables y comunicación entre componentes](#4-componentes-reutilizables-y-comunicación-entre-componentes)
  - [4.1. Composición: una interfaz hecha de piezas](#41-composición-una-interfaz-hecha-de-piezas)
  - [4.2. Propiedades: los datos que entran del padre](#42-propiedades-los-datos-que-entran-del-padre)
  - [4.3. Eventos: los avisos que suben al padre](#43-eventos-los-avisos-que-suben-al-padre)
  - [4.4. Huecos de contenido: plantillas de render](#44-huecos-de-contenido-plantillas-de-render)
  - [4.5. Reglas de la relación padre e hijo](#45-reglas-de-la-relación-padre-e-hijo)
  - [4.6. Claves y componentes dinámicos](#46-claves-y-componentes-dinámicos)
  - [4.7. Estilos aislados por componente](#47-estilos-aislados-por-componente)
  - [4.8. Buenas prácticas](#48-buenas-prácticas)
  - [4.9. Reto: monta el catálogo de Funkos que se habla entre piezas](#49-reto-monta-el-catálogo-de-funkos-que-se-habla-entre-piezas)
    - [4.9.1. Contexto](#491-contexto)
    - [4.9.2. Modelo de datos](#492-modelo-de-datos)
    - [4.9.3. Retos](#493-retos)



# 4. Componentes reutilizables y comunicación entre componentes

> 💡 **Punto de partida:** Abres Discord y ves cuatro zonas a la vez: la barra de servidores, la lista de canales, los mensajes y el panel de usuarios. Ninguna de las cuatro se entera de lo que pasa en las otras, y sin embargo la pantalla funciona como una sola. Esa convivencia no es magia: es un padre que baja datos y unos hijos que suben avisos. En este punto aprendes el idioma completo en el que se hablan las piezas de una interfaz.

En este punto aprenderás a componer pantallas con piezas, a pasar datos al hijo con propiedades, a recibir sus avisos con eventos, a dejarle un hueco para contenido ajeno, y a aplicar las reglas que mantienen la relación sana (con sus claves y sus estilos propios).

**Objetivos de aprendizaje:**

- Montar una pantalla componiendo componentes padre e hijo
- Pasar datos hacia abajo con `[Parameter]` y detectar parámetros olvidados
- Subir avisos con `EventCallback` y `EventCallback<T>` sin acoplar piezas
- Dejar huecos de contenido con `RenderFragment` y rellenarlos desde el padre
- Aplicar `@key`, componentes dinámicos y estilos aislados con criterio

> 📝 **Nota:** seguimos con ProductosApp: el catálogo que montabas con una lista pasa a ser una pantalla compuesta, con su listado, su tarjeta y su panel de detalle.

## 4.1. Composición: una interfaz hecha de piezas

Una pantalla no se escribe de un tirón: se monta. El componente principal (el padre) contiene a otros (los hijos), y cada hijo puede contener a los suyos. El resultado es un árbol donde cada pieza tiene su función y su nombre. Y en cuanto hay dos piezas en pantalla aparece la pregunta de este punto: ¿cómo se hablan?

```razor
@* Pages/Catalogo.razor: la página es el padre de todo *@
@page "/catalogo"

<h1>Catálogo</h1>

<ListaProductos Productos="visibles" OnSeleccionar="MostrarDetalle" />

@if (seleccionado is not null)
{
    <PanelDetalle Producto="seleccionado" OnCerrar="() => seleccionado = null" />
}

@code {
    private List<Producto> visibles = RepositorioProductos.ObtenerTodos();
    private Producto? seleccionado;

    private void MostrarDetalle(Producto p) => seleccionado = p;
}
```

El patrón se repite en toda la interfaz moderna: una pieza que coordina, piezas que pintan y piezas que enseñan detalles. Cuando una pantalla crece, no se alarga el fichero: se parten las piezas y se cuelgan unas de otras.

```mermaid
graph TD
    A["La pantalla<br/>padre que coordina"] --> B["Listado<br/>pinta la colección"]
    A --> C["Detalle<br/>pinta lo elegido"]
    B --> D["Tarjeta<br/>una fila"]
    D --> E["Badge de estado<br/>una etiqueta"]
    C --> F["Panel de acciones<br/>botones"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#9C27B0,color:#fff
    style F fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Discord. Cada zona de la pantalla es un componente con su responsabilidad: la barra de servidores no sabe cuántos mensajes hay, y la lista de mensajes no sabe qué servidor estás visitando; las dos solo reciben lo que necesitan y avisan cuando se les pulsa algo.

> 💡 **Consejo:** piensa la pantalla como un organigrama, no como un párrafo largo. Si no sabes nombrar a una pieza, todavía no sabes qué hace: nómbrala y tendrás su fichero.

## 4.2. Propiedades: los datos que entran del padre

¿Cómo llega a una pieza lo que decide otra? Para eso el padre le pasa datos al hijo: basta con que el hijo exponga propiedades con `[Parameter]`. El padre las escribe como si fueran atributos del HTML, y Blazor hace de traductor entre esa etiqueta y la propiedad de C#.

```razor
@* Components/TarjetaProducto.razor: lo que el hijo está dispuesto a recibir *@
<article class="tarjeta">
    <h3>@Producto.Nombre</h3>
    <p>@Producto.Precio.ToString("N2") EUR</p>
</article>

@code {
    [Parameter, EditorRequired]
    public Producto Producto { get; set; } = default!;
}
```

```razor
@* El padre, que rellena la etiqueta *@
<TarjetaProducto Producto="p" />
```

El nombre del atributo tiene que corresponderse con el de la propiedad: si pones un nombre distinto, la propiedad se queda en su valor por defecto y la pieza pinta un hueco sin dar ningún error, que es justo lo que previene `EditorRequired`. Las mayúsculas no importan en esa correspondencia, pero el resto del nombre sí.

| Lo que baja del padre | Ejemplo en la etiqueta |
|---|---|
| Un valor simple | `<TarjetaProducto Cargando="true" />` |
| Un objeto de datos | `<TarjetaProducto Producto="p" />` |
| Una colección | `<ListaProductos Productos="visibles" />` |
| Un valor calculado | `<TarjetaProducto Precio="p.Precio * 1.21m" />` |

📌 **Ejemplo real:** Spotify. La tarjeta de una canción no sabe de qué lista viene: recibe título, artista y duración como parámetros, y por eso la misma tarjeta sirve en la búsqueda, en la cola y en el perfil.

> ⚠️ **Advertencia:** el parámetro olvidado es el error número uno de esta relación. `EditorRequired` te avisa en desarrollo, pero la pieza no deja de pintar: sin los datos, pinta su valor por defecto, que muchas veces es un vacío que cuesta ver.

> 💡 **Consejo:** trata los parámetros como la configuración de la pieza: mientras más cortos y de solo lectura, mejor. Si le pasas cinco parámetros, casi siempre lo que debes pasar es un solo objeto.

## 4.3. Eventos: los avisos que suben al padre

El hijo no manda en la pantalla, avisa. Para eso tiene los eventos: propiedades de tipo `EventCallback` que el padre rellena con un método suyo. Cuando la pieza hija ejecuta el callback, está llamando al padre sin importarse cómo se llama ni qué tiene dentro.

```razor
@* Components/TarjetaProducto.razor, con su aviso *@
<article class="tarjeta">
    <h3>@Producto.Nombre</h3>
    <button @onclick="() => OnFavorito.InvokeAsync(Producto)">Marcar favorito</button>
</article>

@code {
    [Parameter, EditorRequired]
    public Producto Producto { get; set; } = default!;

    [Parameter]
    public EventCallback<Producto> OnFavorito { get; set; }
}
```

```razor
@* El padre recibe el aviso y decide qué hacer con su estado *@
<TarjetaProducto Producto="p" OnFavorito="MarcarFavorito" />

@code {
    private void MarcarFavorito(Producto p)
    {
        favoritos.Add(p);
        // Como cualquier manejador, al terminar la pantalla vuelve a pintarse
    }
}
```

La diferencia entre las dos formas de evento es si el hijo manda algo con el aviso:

| Forma | Cuándo | Ejemplo |
|---|---|---|
| `EventCallback` | Solo avisa, sin dato | "He terminado", "Ciérrame" |
| `EventCallback<T>` | Avisa con un dato | "Este es el producto pulsado" |
| `Action` o `Func<T>` | Aviso crudo, sin repintado automático | Casos pocos frecuentes; `EventCallback` repinta por ti |

```mermaid
sequenceDiagram
    participant P as Padre (la pantalla)
    participant H as Hijo (la tarjeta)

    P->>H: Le baja el producto (parámetro)
    Note over H: El usuario pulsa
    H->>P: Sube el aviso OnFavorito(producto)
    P->>P: Cambia su estado (lista de favoritos)
    Note over P: El padre se repinta<br/>y con él, sus hijos
```

📌 **Ejemplo real:** Amazon. El botón "Añadir a la cesta" de una tarjeta no lleva la cuenta: solo avisa a la pantalla. Quien suma y pinta el contador de la cesta es el padre, que ve todas las tarjetas a la vez.

> ⚠️ **Advertencia:** el hijo nunca debe tocar el estado del padre: solo ejecuta el callback que le pasaron. Si necesitas que el padre haga algo, le dices que lo haga; el que decide siempre es el de arriba.

## 4.4. Huecos de contenido: plantillas de render

A veces el hijo no recibe datos, recibe contenido escrito por otro. Para eso están los huecos (`RenderFragment`): trozos de plantilla que el padre escribe y que el hijo pinta en su sitio.

```razor
@* Components/PanelAviso.razor: el marco, con un hueco en medio *@
<div class="aviso">
    <div class="aviso-cuerpo">
        @ChildContent
    </div>
    <button @onclick="OnCerrar">Cerrar</button>
</div>

@code {
    [Parameter]
    public RenderFragment? ChildContent { get; set; }

    [Parameter]
    public EventCallback OnCerrar { get; set; }
}
```

```razor
@* El padre rellena el hueco con su propio contenido *@
<PanelAviso OnCerrar="Ocultar">
    <p>Hay <strong>@pendientes</strong> mensajes sin leer.</p>
</PanelAviso>
```

El nombre `ChildContent` es convención y por eso se escribe como contenido normal entre la etiqueta de apertura y la de cierre. Cuando el hueco necesita un dato de lo que pinta, se usa un fragmento con contexto, que se declara con un tipo genérico y se usa con `Context`.

| Fragmento | Qué recibe | Cuándo |
|---|---|---|
| `RenderFragment` | Nada: solo pinta lo que le pongan | Huecos de contenido general |
| `RenderFragment<T>` | Un contexto de datos por cada pieza | Cuando el hueco repite o formatea lo que le dan |

📌 **Ejemplo real:** Instagram. El mismo marco de publicación recibe en su interior el texto, las fotos o los avisos según lo que estés haciendo: el marco no cambia, cambia lo que otro componente escribe dentro.

> 💡 **Consejo:** un hueco con nombre propio (`ChildContent`) basta en el 90 % de los casos. Si tu componente necesita tres huecos diferentes, probablemente son dos componentes.

## 4.5. Reglas de la relación padre e hijo

La relación tiene una dirección fija, y conocerla ahorra media hora de depuración: los datos bajan como parámetros y los avisos suben como eventos. Nada más cruza la línea.

```mermaid
graph LR
    A["Estado del padre"] -->|"baja como<br/>[Parameter]"| B["El hijo pinta<br/>con esos datos"]
    B -->|"sube como<br/>EventCallback"| A
    C["La pantalla se repinta"] -->|"pasa parámetros<br/>nuevos"| B

    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#607D8B,color:#fff
```

| Regla | Por qué |
|---|---|
| **Los parámetros los pone el padre** | El hijo es una función de lo que recibe: si cambia lo que recibe, se repinta solo |
| **El hijo no modifica sus parámetros** | Cambiarlos sería mentir: la próxima pintada del padre se los devolvería |
| **El estado del hijo es suyo** | El padre no debería mirar dentro de la pieza para saber lo que muestra |
| **Los avisos van con `EventCallback`** | Repintan al padre automáticamente y desacoplan las piezas |
| **Los objetos mutables se tocan con cuidado** | Si los dos ven la misma lista, los dos se enteran; si debe enterarse solo el padre, que sea él quien la cambie |

📌 **Ejemplo real:** Glovo. La pantalla del pedido le baja al mapa la posición del repartidor (dato que baja) y el mapa le devuelve al contenedor el clic en "zoom" (aviso que sube): ninguno de los dos sabe el nombre del otro, solo su contrato.

> ⚠️ **Advertencia:** el error clásico es modificar la lista que te pasaron desde el hijo "para ahorrar un aviso". Funciona hasta que el padre repinta y su copia vuelve a imponerse: lo que se recibe, se lee; para cambiarlo, se avisa.

> 💡 **Consejo:** si estás dudando de quién debe guardar un dato, ponlo donde se usa de verdad. Casi siempre el estado de la pantalla es del padre, y el hijo solo pinta lo que le dan.

## 4.6. Claves y componentes dinámicos

Cuando una lista cambia (se ordena, se filtra, se añade), Blazor necesita saber qué elemento es cuál para no llevarse el estado de una fila a otra. Eso se lo dice la clave con `@key`. ¿Alguna vez te has quedado el texto de una fila en otra tras reordenar? Casi nunca es un fallo del navegador: es una lista sin clave. Y cuando la pieza que hay que montar no se sabe hasta que se ejecuta, se usa el componente dinámico.

```razor
@* Sin clave, el estado sigue a la posición; con clave, sigue al elemento *@
@foreach (var p in productos)
{
    <TarjetaProducto @key="p.Id" Producto="p" />
}
```

```razor
@* Componente dinámico: la pieza se decide en tiempo de ejecución *@
<DynamicComponent Type="tipoPanel" Parameters="parametros" />

@code {
    private Type tipoPanel = typeof(TarjetaProducto);

    private Dictionary<string, object> parametros = new()
    {
        [nameof(TarjetaProducto.Producto)] = productoActual
    };
}
```

```mermaid
graph TD
    A["La lista cambia<br/>se ordena o se filtra"] --> B{"¿Lleva @key?"}
    B -->|"Sí"| C["Blazor reconoce cada elemento<br/>SU ESTADO LOS SIGUE"]
    B -->|"No"| D["Blazor compara por posición<br/>EL ESTADO SE QUEDA EN SU FILA"]
    C --> E["La fila correcta<br/>muestra lo correcto"]
    D --> F["Una fila arrastra<br/>el estado de otra"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#f44336,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#f44336,color:#fff
```

📌 **Ejemplo real:** WhatsApp. Cuando llegan mensajes mientras miras el hilo, las burbujas nuevas se quedan pegadas a su mensaje y no a su posición: es exactamente el trabajo de la clave, que evita que un texto acabe en la burbuja equivocada.

> ⚠️ **Advertencia:** si ordenas una lista de piezas con estado interno (desplegables, favoritos, campos con texto) y no pones `@key`, verás el estado cambiar de sitio al reordenar. Es un efecto raro de ver y fácil de arreglar: una clave por elemento.

## 4.7. Estilos aislados por componente

Cada pieza puede traer su propia hoja de estilos, en un fichero `.razor.css` junto a su plantilla. Al compilar, el proyecto los junta todos en un único fichero de estilos de componentes y añade a cada regla un marcador de alcance, de modo que lo tuyo no se cuela en lo ajeno.

```razor
@* Components/TarjetaProducto.razor *@
<article class="tarjeta">
    <h3>@Producto.Nombre</h3>
    <span class="precio">@Producto.Precio.ToString("N2") EUR</span>
</article>
```

```css
/* Components/TarjetaProducto.razor.css: estilos solo de esta pieza */
.tarjeta {
    border: 1px solid #ccc;
    padding: 1rem;
    border-radius: 8px;
}

.tarjeta h3 {
    margin-top: 0;
}

/* ::deep: desde mi regla llego al contenido de una pieza hija */
.tarjeta:hover ::deep .precio {
    color: #2196f3;
}
```

El enlace al fichero juntado ya viene en la carcasa de la aplicación, en `App.razor`, con el nombre del proyecto seguido de `.styles.css`; no hay que añadirlo a mano.

📌 **Ejemplo real:** Airbnb. Cada tarjeta de alojamiento lleva su pinta propia con sus reglas al lado de su plantilla: cambiar el efecto al pasar el ratón por encima de una tarjeta no toca ni la barra de búsqueda ni el mapa, aunque las tres estén en la misma pantalla.

> 💡 **Consejo:** estilos junto a su pieza y nombres de clase cortos y suyos. Si te encuentras escribiendo selectores que empiezan por el nombre de otra pieza, estás acoplando lo que iba separado.

## 4.8. Buenas prácticas

- **Baja con datos, sube con avisos**: `EventCallback` hacia arriba, `[Parameter]` hacia abajo, y nada más cruza
- **Parámetros de solo lectura**: el hijo lee lo que recibe; para cambiarlo, avisa al padre
- **`@key` en toda lista que cambia**: especialmente si sus filas tienen estado propio
- **Un hueco, un propósito**: `ChildContent` basta; tres huecos suelen ser dos componentes
- **Estilos junto a su pieza**: `.razor.css` con alcance propio, `::deep` solo cuando haga falta
- **Nómbralo antes de escribirlo**: si una pieza no tiene nombre claro, todavía no tiene diseño

## 4.9. Reto: monta el catálogo de Funkos que se habla entre piezas

> Compón tu cliente con listado, tarjeta y panel de detalle: los datos bajan, los avisos suben, cada pieza lleva sus estilos y su clave, y nada de eso se paga con recargas.

### 4.9.1. Contexto

**Paso 0:** en papel, dibuja el árbol de tu pantalla (pantalla, listado, tarjeta, panel) y anota en cada flecha qué dato baja y qué aviso sube. El repositorio en memoria del punto 01 sigue siendo la fuente.

### 4.9.2. Modelo de datos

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

### 4.9.3. Retos

1. **En papel primero:** termina el árbol con sus flechas de "dato que baja" y "aviso que sube"; ese dibujo es lo que se pega en el README
2. Crea `Components/TarjetaFunko.razor` con `[Parameter, EditorRequired]` de la figura y una propiedad de evento `EventCallback<Funko> OnVerFicha`
3. En la página `/funkos`, monta el listado pasándole cada figura a su tarjeta y poniendo `@key` con el `id` en el `@foreach`
4. Cuando el usuario pulse el botón de la tarjeta, el aviso sube al padre, que guarda la figura elegida y monta debajo `Components/PanelFunko.razor` con el detalle; comprueba con **F12** que ningún aviso genera una petición de documento nueva
5. Dale a `PanelFunko` un hueco `ChildContent` donde la página meta el bloque de "etiquetas de la figura" y comprueba que el contenido del hueco lo escribe la página, no el panel
6. Crea `Components/TarjetaFunko.razor.css` con sus reglas y comprueba con **F12** que las reglas llegan marcadas con el alcance del componente y que al cambiarlas no se cuelan en el resto de la página
7. Comprueba que la página responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Reordena la lista (por precio o por nombre) dejando las filas desplegadas y comprueba que cada despliegue sigue pegado a su figura
- Usa `DynamicComponent` para que el panel de detalle se decida en tiempo de ejecución según la categoría elegida

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Composición** | Una pantalla es un árbol de piezas; cada una con su responsabilidad y su nombre |
| **Parámetros** | Los datos bajan con `[Parameter]`; `EditorRequired` avisa de los olvidos |
| **Eventos** | Los avisos suben con `EventCallback` y repintan al padre sin acoplar piezas |
| **Huecos** | `RenderFragment` deja que otro componente escriba dentro de la pieza |
| **Reglas** | El hijo lee lo que recibe y avisa lo que necesita; nada más cruza la línea |
| **Claves y estilos** | `@key` mantiene el estado pegado a su elemento; `.razor.css` mantiene el estilo pegado a su pieza |
| **Comprobado** | Árbol dibujado en el README; tarjetas con `@key` que conservan su estado al reordenar; panel con hueco relleno por la página; estilos con alcance; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto vuelve a moverse la pantalla: el enlazado de datos en un sentido y en dos, los eventos del navegador con sus manejadores y la modificación dinámica de la estructura.
