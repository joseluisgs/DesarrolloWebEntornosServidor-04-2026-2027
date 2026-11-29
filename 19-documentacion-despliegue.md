- [19. Documentación de la interfaz y despliegue](#19-documentación-de-la-interfaz-y-despliegue)
  - [19.1. Qué documentar de un componente](#191-qué-documentar-de-un-componente)
  - [19.2. Accesibilidad en la plantilla](#192-accesibilidad-en-la-plantilla)
  - [19.3. Catálogo de componentes del proyecto](#193-catálogo-de-componentes-del-proyecto)
  - [19.4. Publicar el modo servidor y el modo cliente](#194-publicar-el-modo-servidor-y-el-modo-cliente)
  - [19.5. El huésped de escritorio y el despliegue en Docker y nube](#195-el-huésped-de-escritorio-y-el-despliegue-en-docker-y-nube)
  - [19.6. Buenas prácticas](#196-buenas-prácticas)
  - [19.7. Reto: documenta y entrega tu cliente de Funkos](#197-reto-documenta-y-entrega-tu-cliente-de-funkos)
    - [19.7.1. Contexto](#1971-contexto)
    - [19.7.2. Entregables](#1972-entregables)
    - [19.7.3. Retos](#1973-retos)



# 19. Documentación de la interfaz y despliegue

> 💡 **Punto de partida:** Te llega una librería de componentes de otra persona y en dos minutos sabes usar su tarjeta: los parámetros están documentados, hay un ejemplo de uso y su CSS no te rompe la página. Ahora da la vuelta: la que has construido tú, ¿puede alguien usarla sin preguntarte? Y la que ya funciona en tu equipo, ¿cómo llega a la gente? En este punto se cierra el círculo: documentar lo que has hecho y ponerlo en manos del usuario.

En este punto aprenderás qué documentar de un componente, a escribir una plantilla accesible, a montar el catálogo de piezas que se entrega, a publicar el modo servidor y el modo cliente, y a entregar el huésped de escritorio con el despliegue que ya conoces de la unidad anterior.

**Objetivos de aprendizaje:**

- Documentar componentes: parámetros, eventos, estados y ejemplo de uso
- Escribir plantillas accesibles: semántica, etiquetas, foco y texto alternativo
- Montar el catálogo de componentes del proyecto con su ejemplo por pieza
- Publicar el modo servidor y el modo cliente sabiendo qué sale en cada caso
- Entregar el huésped de escritorio y apoyar el despliegue en Docker y nube

> 📝 **Nota:** seguimos con ProductosApp: documentamos sus componentes, comprobamos su accesibilidad y publicamos sus tres casas.

## 19.1. Qué documentar de un componente

Un componente bien documentado responde cuatro preguntas antes de que nadie lo abra: qué hace, qué recibe, qué avisa y cómo se usa. La documentación de C# (`///`) vale aquí igual que en cualquier clase: los parámetros con `[Parameter]` son propiedades públicas y se documentan como tales.

```razor
@* Components/TarjetaFunko.razor *@
@code {
    /// <summary>
    /// Tarjeta de una figura para el listado del catálogo.
    /// </summary>
    /// <param name="Producto">La figura que pinta; obligatoria.</param>
    /// <param name="OnVerFicha">Aviso que sube al padre al pulsar "Ver ficha".</param>
    [Parameter, EditorRequired]
    public Producto Producto { get; set; } = default!;

    /// <summary>
    /// Se dispara cuando el usuario pide ver la ficha completa.
    /// </summary>
    [Parameter]
    public EventCallback<Producto> OnVerFicha { get; set; }
}
```

| Qué se documenta | Dónde |
|---|---|
| Qué hace la pieza | `/// <summary>` de la clase y de sus métodos |
| Qué recibe | `/// <param>` de cada `[Parameter]` |
| Qué avisa | `/// <param>` de cada `EventCallback` |
| En qué estado vive | `/// <remarks>` o comentarios en `@code` |
| Cómo se usa | Un ejemplo en el catálogo (apartado 19.3) |

```mermaid
graph LR
    A["Tu componente"] --> B["¿Qué hace?"]
    B --> C["¿Qué recibe?"]
    C --> D["¿Qué avisa?"]
    D --> E["¿Cómo se usa?"]
    E --> F["Alguien lo usa<br/>SIN PREGUNTARTE"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** AulaChat. Su biblioteca convive con una carpeta `docs/` que explica cada pieza y cada decisión en español; quien llega nuevo al proyecto entiende el chat sin preguntar al autor. La carpeta `docs/` es la continuación natural de esta unidad.

> 💡 **Consejo:** en esta casa, la documentación se exige de verdad: los proyectos compilan con los avisos como errores y sin silenciar el aviso de documentación (CS1591). Si tu componente lleva parámetros sin documentar, el compilador te lo recuerda.

> ⚠️ **Advertencia:** un ejemplo de uso vale más que tres párrafos: el catálogo del apartado siguiente es donde vive el ejemplo, y un componente sin ejemplo es un componente que nadie usará.

## 19.2. Accesibilidad en la plantilla

Accesible no es "bonito para quien ve": es que tu plantilla se pueda operar con teclado, entender con lector de pantalla y no perder por el camino a nadie. Las reglas de la casa dentro de un componente son estas:

| Regla | Mal | Bien |
|---|---|---|
| El botón es botón | `<div @onclick="...">` | `<button @onclick="...">` |
| Etiqueta ligada a su campo | `<label>Nombre</label>` | `<label for="nombre">` + campo con `id="nombre"` |
| Imagen con texto alternativo | `<img src="@url" />` | `<img src="@url" alt="Avatar de Ana" />` o `alt=""` si es decorativa |
| Foco visible y con dirección | El foco se pierde al repintar | `FocusAsync` al primer error y al cambiar de pantalla |
| El orden del DOM es el orden de lectura | Posiciones con CSS que desordenan la lectura | El marcado, de arriba abajo como se ve |

```razor
@* Un campo accesible: etiqueta ligada y aviso asociado *@
<div class="campo">
    <label for="nombre">Nombre de la figura</label>
    <InputText id="nombre" @bind-Value="modelo.Nombre" />
    <ValidationMessage For="@(() => modelo.Nombre)" />
</div>
```

Y dos detalles propios de la interfaz viva: el foco que se mueve al repintar (ya lo hiciste en el punto 10.4) y los cambios que el lector de pantalla debe anunciar. Para eso, el DOM que cambia debe cambiar en sitio y con texto, no solo con clases.

```razor
@* El aviso que debe oír quien no ve la pantalla *@
<div class="alert alert-success" role="status" aria-live="polite">
    Figura guardada correctamente.
</div>
```

Y el otro lado de la accesibilidad es el teclado: un control al que no se llega con Tab es un dibujo, por muy bonito que esté.

```mermaid
graph TD
    A["Pulsas Tab"] --> B{"¿Hay control enfocado?"}
    B -->|"Sí"| C["El foco se ve con su CSS"]
    B -->|"No: es un div con @onclick"| D["El teclado se queda sin camino"]
    C --> E["Enter activa el control"]
    E --> F["La acción se ejecuta<br/>COMO SI FUERA UN RATÓN"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#f44336,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Las administraciones públicas: sus formularios se someten a auditorías de accesibilidad y un campo sin etiqueta ligada o un botón hecho de `div` es un defecto formal. El mismo listado que hace tu `ValidationMessage` con `for`, lo exigen allí.

> 💡 **Truco:** pruebe tu plantilla sin ratón: recórrela entera con Tab y Enter. Si un control no se puede llegar o no se puede activar con Intro, no es un control, es un dibujo.

## 19.3. Catálogo de componentes del proyecto

El catálogo es el índice de tu biblioteca: una fila por pieza, con su propósito y su ejemplo. Es el entregable que convierte un montón de ficheros en algo que otro puede usar, y se mantiene vivo en el README de la práctica.

| Componente | Para qué sirve | Parámetros | Avisos | Ejemplo de uso |
|---|---|---|---|---|
| `TarjetaProducto` | Pinta un artículo en el listado | `Producto` | `OnVerFicha` | `<TarjetaProducto Producto="p" OnVerFicha="Ver" />` |
| `ListadoProductos` | Lista completa con su estado vacío | `Productos`, `Filtro` | `OnSeleccionar` | `<ListadoProductos Productos="items" />` |
| `AltaProducto` | Formulario validado de alta | | `OnGuardado` | `<AltaProducto OnGuardado="Recargar" />` |
| `Avatar` | Imagen de terceros con respaldo | `Nick` | | `<Avatar Nick="ana" />` |

```mermaid
graph LR
    A["Componente nuevo"] --> B["Se documenta con ///"]
    B --> C["Entra en el catálogo"]
    C --> D["Alguien lo copia"]
    D --> E{"¿Funciona a la primera?"}
    E -->|"Sí"| F["Confianza ganada"]
    E -->|"No"| G["Confianza perdida"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#607D8B,color:#fff
    style F fill:#4CAF50,color:#fff
    style G fill:#f44336,color:#fff
```

La última columna es la que se copia tal cual en el README, y tiene que ser una línea que funcione sin tocar nada:

```razor
@* El ejemplo del catálogo: copiable tal cual *@
<TarjetaProducto Producto="p" OnVerFicha="Ver" />
```

📌 **Ejemplo real:** Los design systems de las empresas grandes: una página con cada componente, su ficha de propiedades y su ejemplo copiable; el catálogo que montas aquí es la versión de aula de esa misma idea.

> 💡 **Consejo:** el ejemplo de la última columna tiene que ser copiable y correcto: es lo primero que hará quien use tu pieza, y si está mal, perderás la confianza en la primera prueba.

## 19.4. Publicar el modo servidor y el modo cliente

Publicar es compilar en Release y sacar a la luz lo que un entorno necesita para ejecutarlo. Lo que sale depende del modo elegido en el punto 2, y conviene saberlo de memoria:

| Modo | La orden | Qué sale | Dónde vive después |
|---|---|---|---|
| **Servidor** | `dotnet publish -c Release -o publish` | Tu aplicación lista para ejecutarse con .NET | Servidor con .NET o contenedor (punto 25 de la unidad anterior) |
| **Cliente** | `dotnet publish -c Release -o publish` | Un sitio estático: HTML, JS, estilos y ensamblados | Cualquier servidor de ficheros, IIS, nginx o CDN |
| **Estático + servidor de datos** | Las dos anteriores | Sitio estático + tu API publicada | Cada pieza en su sitio |

```bash
# Publicación de un modo servidor (o de la API)
dotnet publish -c Release -o publish

# Publicación de un cliente WebAssembly: la salida es estática
dotnet publish -c Release -o publish-cliente

# Y la comprobación de siempre, sobre lo publicado
dotnet publish -c Release --self-contained -r linux-x64 -o publish-autocontenido
```

📌 **Ejemplo real:** La propia documentación que has leído este año: se sirve como sitio estático desde un CDN, con ficheros versionados que el navegador cachea, que es exactamente lo que hacías en el punto 8.4.

> ⚠️ **Advertencia:** dos detalles de publicación que duelen tarde: si el cliente se publica en una subcarpeta, el `<base href>` del HTML tiene que apuntar a ella; y si el servidor publica en .NET, el equipo necesita su entorno de ejecución (o publicas autocontenido, que pesa más).

Si publicas el cliente en `/app/`, el HTML que sale de la publicación tiene que decirlo, o todas las rutas relativas se buscarán en la raíz:

```html
<!-- Publicas en /app/: el base apunta a esa subcarpeta -->
<base href="/app/" />
```

> 📝 **Nota:** lo de Docker y nube no se reescribe aquí: es el patrón del punto 25 de la unidad anterior (publicar, copiar en la imagen, ejecutar), con la salvedad de este tema: la imagen del modo servidor lleva el motor de ASP.NET y la del modo cliente es un servidor de ficheros.

## 19.5. El huésped de escritorio y el despliegue en Docker y nube

La ventana de escritorio (punto 15) no viaja en un contenedor ni en un CDN: se entrega como programa. Su publicación es de escritorio, con Windows como requisito y WebView2 como motor de la interfaz, y lo que compruebas es que el `.exe` arranca y pinta.

```bash
# Huésped WPF: publicación para Windows, con .NET incluido o no
dotnet publish -c Release -r win-x64 -o publish-wpf

# Si el equipo destino no tiene .NET instalado, autocontenido:
dotnet publish -c Release -r win-x64 --self-contained -o publish-wpf
```

```mermaid
graph TD
    A["Tu aplicación, tres modos"] --> B["Modo servidor<br/>dotnet publish"]
    A --> C["Modo cliente<br/>dotnet publish"]
    A --> D["Escritorio<br/>dotnet publish -r win-x64"]
    B --> E["Contenedor o servidor .NET<br/>patrón del punto 25"]
    C --> F["Sitio estático o CDN<br/>con sus ficheros versionados"]
    D --> G["Carpeta con el .exe<br/>y WebView2 en el equipo"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#FF9800,color:#fff
    style G fill:#9C27B0,color:#fff
```

| Entrega | Requisito en el equipo destino |
|---|---|
| Servidor con .NET | El motor de ASP.NET instalado en el equipo |
| Servidor autocontenido | Nada: lleva su motor dentro |
| Cliente estático | Un servidor de ficheros (o ninguno, si ya está en el CDN) |
| Escritorio WPF | Windows y el motor de WebView2 (viene con Edge) |

📌 **Ejemplo real:** Tu banco te instala una app de escritorio con su instalador y, además, tiene su banca en el navegador: dos entregas de la misma entidad, dos cadenas de despliegue. Las aplicaciones reales tienen más de una, y saber cuál toca es oficio.

> 💡 **Consejo:** el orden de comprobación es el de siempre, pero sobre lo publicado, nunca sobre tu carpeta de desarrollo: publica, ejecuta lo publicado y ahí mide, prueba y comprueba.

## 19.6. Buenas prácticas

- **Documenta el contrato**: parámetros, avisos y un ejemplo copiable por componente
- **Sin silenciar CS1591**: la documentación que no se escribe, no existe
- **Plantilla con teclado primero**: si no se opera con Tab y Enter, no está terminada
- **Catálogo vivo**: cada pieza nueva entra en el README el mismo día
- **Publica y comprueba sobre lo publicado**: tu carpeta de desarrollo miente
- **Cada modo, su destino**: servidor a contenedor, cliente a estático, escritorio a `.exe`

## 19.7. Reto: documenta y entrega tu cliente de Funkos

> Cierra tu cliente: documentado como librería, con su catálogo, su revisión de accesibilidad y sus tres formas de entrega publicadas.

### 19.7.1. Contexto

**Paso 0:** en papel, lista tus componentes con sus parámetros y avisos (el borrador del catálogo) y las tres entregas que va a tener tu aplicación. La guía de comandos, la del punto 00; el despliegue de contenedor, el del punto 25 de la unidad anterior.

### 19.7.2. Entregables

| Entregable | Dónde vive | Qué comprueba |
|---|---|---|
| XMLDoc de los componentes | Los ficheros `.razor` o sus parciales | Compila sin avisos de documentación |
| Catálogo de componentes | README de la práctica | Una fila por pieza, con ejemplo copiable |
| Revisión de accesibilidad | La propia plantilla | Teclado, etiquetas y alternativas |
| Publicaciones (cliente, servidor, escritorio) | Carpetas `publish` | Cada una arranca lo publicado |

### 19.7.3. Retos

1. **En papel primero:** el borrador del catálogo y el mapa de entregables; eso va al README
2. Documenta con `///` los parámetros y los avisos de tus componentes; comprueba que el proyecto compila con los avisos como errores y **sin** suprimir CS1591
3. Rellena el catálogo completo en el README de la práctica: componente, para qué sirve, parámetros, avisos y ejemplo copiable; comprueba que cada ejemplo es correcto (cópialo a un componente de prueba)
4. Revisa la accesibilidad de tus plantillas: etiquetas ligadas con `for`/`id`, botones de verdad, `alt` en las imágenes y recorrido con Tab; anota en el README lo que corregiste
5. Publica el cliente con `dotnet publish -c Release -o publish-cliente` y comprueba que la carpeta es estática y que lo publicado arranca (sírvelo y pídelo: respuesta **200**)
6. Publica el modo servidor y comprueba que lo publicado se ejecuta con `dotnet` y responde **200**
7. Publica el huésped de escritorio con `-r win-x64` y comprueba que el `.exe` publicado abre la ventana con la lista pintada
8. Comprueba que la consola del navegador está sin errores y que los tests del punto 17 siguen en verde

**Puntos extra:**

- Crea el Dockerfile del modo servidor siguiendo el punto 25 de la unidad anterior, levanta la imagen y pídela: **200** desde el contenedor
- Publica el cliente en una subcarpeta y comprueba que ajustas el `<base href>` para que todo cargue

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Contrato documentado** | `///` en parámetros y avisos, con ejemplo copiable en el catálogo |
| **Accesibilidad** | Semántica real, etiquetas ligadas, foco con dirección y texto alternativo |
| **Catálogo** | Una fila por pieza: para qué sirve, qué recibe, qué avisa y su ejemplo |
| **Publicar** | Release y salida según el modo: ejecutable, estático o `.exe` de Windows |
| **Cada destino** | Servidor a contenedor o equipo con .NET; cliente a CDN; escritorio a programa |
| **Comprobado** | Compilación sin CS1591; catálogo completo en el README; recorrido de teclado anotado; tres carpetas `publish` arrancando con **200**; tests en verde |

**¿Qué viene después?**

En el siguiente punto se cierra la unidad: el mapa conceptual de todo lo visto, los errores que más duele repetir y la checklist para el examen.
