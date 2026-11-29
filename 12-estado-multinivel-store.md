- [12. Comunicación multinivel y estado centralizado](#12-comunicación-multinivel-y-estado-centralizado)
  - [12.1. Por qué no basta el estado de cada componente](#121-por-qué-no-basta-el-estado-de-cada-componente)
  - [12.2. Comunicación multinivel con valores en cascada](#122-comunicación-multinivel-con-valores-en-cascada)
  - [12.3. Los límites de la cascada profunda](#123-los-límites-de-la-cascada-profunda)
  - [12.4. Por qué una store central](#124-por-qué-una-store-central)
  - [12.5. La store de AulaChat: chat y sesión](#125-la-store-de-aulachat-chat-y-sesión)
  - [12.6. Persistencia del estado: recarga, sesión y navegador](#126-persistencia-del-estado-recarga-sesión-y-navegador)
  - [12.7. Servicio inyectado, estado en cascada o store](#127-servicio-inyectado-estado-en-cascada-o-store)
  - [12.8. Buenas prácticas](#128-buenas-prácticas)
  - [12.9. Reto: una store central para tu cliente de Funkos](#129-reto-una-store-central-para-tu-cliente-de-funkos)
    - [12.9.1. Contexto](#1291-contexto)
    - [12.9.2. Modelo de datos](#1292-modelo-de-datos)
    - [12.9.3. Retos](#1293-retos)



# 12. Comunicación multinivel y estado centralizado

> 💡 **Punto de partida:** Estás escuchando Spotify en el navegador: el reproductor de abajo, la lista de la canción actual y el icono de arriba dicen todos lo mismo a la vez. Ninguno de los tres es padre de otro, y sin embargo los tres se enteran. ¿Por dónde les llega la noticia? En este punto resolvemos esa conversación: cómo se llevan datos componentes que no son familia, y por qué casi todas las aplicaciones acaban con una sola casa donde vive el estado.

En este punto aprenderás por qué el estado de cada pieza no basta, a pasar valores por toda la rama con la cascada, a ver dónde se rompe la cascada profunda, a montar una store central con una sola fuente de verdad, a verlo hecho en la store de AulaChat, a persistir el estado que debe sobrevivir y a elegir entre servicio, cascada y store.

**Objetivos de aprendizaje:**

- Plantear el problema del dato compartido entre piezas que no son padre ni hijo
- Pasar valores en cascada con `CascadingValue` y recibirlas con `[CascadingParameter]`
- Explicar por qué la cascada profunda deja de ser cómoda y qué cuesta
- Montar una store central: fuente única, lectura por suscripción y escritura por acciones
- Persistir el estado que debe sobrevivir a la recarga, en cada huésped
- Elegir entre servicio inyectado, cascada y store según el problema

> 📝 **Nota:** seguimos con ProductosApp: el filtro, el contador de favoritos y la cabecera de este punto comparten el catálogo de siempre.

## 12.1. Por qué no basta el estado de cada componente

Ya sabes bajar datos de padre a hijo y subir avisos de hijo a padre. El problema de este punto es otro: tres componentes necesitan el mismo dato y ninguno es padre del otro. Con lo que sabes hasta ahora, solo hay dos caminos malos: copiar el dato en cada pieza (y que nadie se sincronice) o subirlo todo al abuelo para que lo baje por las dos ramas (y amontonar parámetros ajenos).

```mermaid
graph TD
    subgraph Pantalla
    A["Cabecera<br/>contador de favoritos"]
    B["Listado<br/>botón de favorito"]
    C["Panel lateral<br/>resumen de favoritos"]
    end
    D["El mismo dato:<br/>¿dónde vive?"]
    D -->|"copia 1"| A
    D -->|"copia 2"| B
    D -->|"copia 3"| C
    A -.->|"¿se enteran<br/>las otras?"| C

    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#607D8B,color:#fff
```

📌 **Ejemplo real:** Spotify. La canción que suena la necesitan el reproductor de abajo, el icono de arriba y la lista del álbum: tres piezas sin parentesco y un solo estado. Si cada una guardase la suya, en dos minutos estarían desincronizadas.

> 💡 **Analogía:** es la pizarra de un restaurante: no se la pasa el jefe de cocina al camarero y después al caja a mano; se escribe una vez en un sitio al que todos miran. La store central es esa pizarra.

## 12.2. Comunicación multinivel con valores en cascada

El recurso de la casa para bajar datos sin que cada componente lo reciba a mano es la cascada: envuelves una rama en un `CascadingValue` y cualquiera de dentro lo pide con `[CascadingParameter]`, al nivel que esté, sin que los intermedios se enteren.

```razor
@* En la pantalla: se envuelve la rama entera *@
<CascadingValue Value="catalogo" Name="Catalogo">
    <CabeceraFavoritos />
    <ListadoProductos />
</CascadingValue>
```

```razor
@* En cualquier descendiente, aunque nadie se lo haya pasado *@
@code {
    [CascadingParameter(Name = "Catalogo")]
    private List<Producto> catalogo { get; set; } = [];
}
```

El `Name` distingue varias cascadas conviviendo en la misma rama; si solo hay una, puede ir sin nombre. Y si el valor nunca cambia, `IsFixed="true"` le dice al motor que no hace falta volver a pintar a los suscritos cuando se propague.

📌 **Ejemplo real:** El modo claro/oscuro de cualquier aplicación: se define en lo alto y lo recibe hasta el último botón, sin que un solo componente intermedio sepa que existe.

| Cascada | Para qué |
|---|---|
| `CascadingValue<T>` con `Value` | El dato que baja |
| `Name` | Varias cascadas en la misma rama |
| `IsFixed="true"` | Valores que no cambian: ahorra pintadas |
| `[CascadingParameter]` | El recibidor, en cualquier descendiente |

> ⚠️ **Advertencia:** la cascada no es mágica: si el valor cambia, todos los que lo reciben se repintan. Envolver en cascada una lista que cambia a cada segundo es convertir una actualización local en una actualización de toda la rama.

## 12.3. Los límites de la cascada profunda

La cascada se lee bien al principio y se vuelve ciega al crecer. Con dos niveles, se entiende; con seis, nadie sabe de dónde sale el dato que aparece en el último componente: el hilo es invisible en el código de quien lo recibe.

| La cascada profunda... | Por qué duele |
|---|---|
| **No se ve en la firma** | Quien recibe no sabe quién lo manda ni cuántos niveles hay encima |
| **Repinta de más** | Un cambio del valor notifica a todos los suscritos de la rama |
| **Se enreda con el diseño** | El árbol de componentes se modela para que el dato pase, no para el usuario |
| **Se complica al probar** | Para montar una pieza hace falta montar toda la cascada por encima |

📌 **Ejemplo real:** Un panel de administración con el filtro de fechas bajando por cinco plantillas distintas: quien toca el filtro no sabe cuántas piezas se van a repintar, ni cuántos componentes se han colgado de él por el camino.

> 💡 **Consejo:** si un `[CascadingParameter]` ha estado vivo seis meses sin que cambie su valor, píselo con `IsFixed="true"`; y si el dato lo necesitan piezas que no son de la misma rama, ya estás en el apartado siguiente.

## 12.4. Por qué una store central

La store central es la respuesta al problema del 12.1 con una sola regla: **un único sitio donde vive el estado, al que todos leen y al que solo se le escribe de una forma**. Los componentes no se pasan datos entre ellos; leen de la store y le mandan acciones.

```mermaid
graph TD
    A["Cabecera"] -->|"lee"| S["La store<br/>SINGLETON"]
    B["Listado"] -->|"lee"| S
    C["Panel lateral"] -->|"lee"| S
    A -->|"manda acciones<br/>AñadirFavorito, CambiarFiltro"| S
    S -->|"notifica a los suscritos"| A
    S -->|"notifica"| B
    S -->|"notifica"| C

    style S fill:#9C27B0,color:#fff
    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#4CAF50,color:#fff
```

Las tres reglas del patrón, que es el mismo que usan Redux o Pinia con otros nombres:

- **Fuente única**: una sola copia del estado, registrada en el contenedor de servicios
- **Lectura por suscripción**: quien lo necesita se suscribe y se enterará de cada cambio
- **Escritura por acciones**: nadie modifica el estado a mano; se le manda una acción y la store decide

📌 **Ejemplo real:** El cesta de Amazon: una sola cesta viva a la que miran la cabecera con su contador, la página del producto con su botón y el checkout con su total. Cambias una cantidad en un sitio y los tres se enteran, porque no hay tres cestas: hay una.

> 📝 **Nota:** la store no sustituye al parámetro: para datos de una pantalla concreta, el parámetro sigue siendo más claro. La store es para lo que es de la aplicación entera: sesión, preferencias, cesta, colecciones compartidas.

> 💡 **Consejo:** el nombre del patrón importa menos que la disciplina: si alguien puede modificar el estado desde un manejador cualquiera, ya no hay store, hay memoria compartida con suerte.

## 12.5. La store de AulaChat: chat y sesión

El cliente de clase tiene dos stores y son la columna vertebral de su interfaz: `ChatStore` (mensajes, canales, usuarios conectados, estado de conexión) y `SesionStore` (el nick y el canal recordados). Ambas siguen el patrón completo del apartado anterior, con Rx.NET debajo.

| Pieza de la store de AulaChat | Qué es |
|---|---|
| `BehaviorSubject<T>` por flujo | El estado vivo, un observable por cada trozo |
| `IObservable<T>` público | Lo que leen los componentes (solo lectura) |
| Acciones (`ConectarAsync`, `EnviarAsync`...) | Lo único que escribe, y siempre desde fuera |
| `IChatStore` como interfaz | El contrato que se inyecta y se puede sustituir en pruebas |
| Singleton registrado en `AddChatStores` | Una store por pestaña, compartida por todos los componentes |

```csharp
// La forma de la store de la casa: primaria constructor y observables de solo lectura
public class SesionStore(ILocalStorageService almacenamiento, ILogger<SesionStore>? log = null)
    : ISesionStore
{
    private readonly BehaviorSubject<string?> nick = new(null);

    public IObservable<string?> Nick => nick.AsObservable();

    // Acción pública: el único camino de escritura
    public void Recordar(string valor) => nick.OnNext(valor);
}
```

Y en el componente, el ciclo de suscripción que ya conoces del punto 03, aplicado a la store:

```razor
@implements IDisposable

@code {
    private IDisposable? suscripcion;

    protected override void OnInitialized()
        => suscripcion = Sesion.Nick.Subscribe(_ => _ = InvokeAsync(StateHasChanged));

    public void Dispose() => suscripcion?.Dispose();
}
```

📌 **Ejemplo real:** AulaChat. Ningún componente de su interfaz le pasa datos a otro con `EventCallback`: el que necesita algo lo lee de la store y el que quiere cambiar algo le manda una acción. La tierna red de padres e hijos se sustituye por una pizarra central.

> ⚠️ **Advertencia:** la store vive tan fuera de los componentes que también vive fuera de sus ciclos: si te suscribes en `OnInitialized`, desuscríbete en `Dispose`. La store no muere con la pieza, y esa es justamente la fuga que hay que cerrar.

## 12.6. Persistencia del estado: recarga, sesión y navegador

La store central vive en memoria, y la memoria se va con la pestaña. Lo que debe sobrevivir a la recarga, se guarda en el sitio que corresponde a cada huésped: el navegador tiene el suyo, el escritorio el suyo y el servidor el suyo.

| Qué debe sobrevivir | Dónde se guarda | Ejemplo |
|---|---|---|
| Preferencias y sesión recordada (navegador) | `localStorage` | El nick y el canal recordados |
| Cosas de la sesión (navegador) | `sessionStorage` | Lo que vive mientras está la pestaña |
| Datos de verdad | Base de datos o API | Mensajes, pedidos, figuras |
| Estado del circuito (servidor) | El servidor, con persistencia de circuito | Formularios a medio rellenar |
| Cualquier cosa (escritorio) | Un fichero de configuración en el equipo | La sesión de la ventana de Windows |

En el navegador, el `localStorage` se pide con el puente del punto 11; en el escritorio, sin navegador, se guarda con un fichero. Y el orden de las operaciones importa: guardar puede fallar (almacén lleno, permisos), así que se guarda con cuidado y se lee con fallo seguro.

📌 **Ejemplo real:** AulaChat. Su `SesionStore` recuerda el nick del usuario en el navegador con `localStorage` (y en la ventana de escritorio, con un fichero en el equipo): cambias de pestaña, vuelves, y el formulario sigue con tu nombre.

> 💡 **Consejo:** la regla para decidir es corta: ¿si se pierde, pierdes dinero, datos o al usuario? Si la respuesta es sí, va a base de datos; si es "pierdo una comodidad", va al almacenamiento del navegador.

> ⚠️ **Advertencia:** nada sensible en el `localStorage`: lo puede leer cualquier script de la página. El token de una sesión es materia del punto 16; aquí solo guardamos preferencias y recordatorios.

## 12.7. Servicio inyectado, estado en cascada o store

Tres caminos, tres oficios. La tabla es la decisión entera del punto, y conviene tenerla en la cabeza antes de escribir la primera línea.

| | Servicio inyectado | Estado en cascada | Store central |
|---|---|---|---|
| **Para qué** | Operaciones sin estado que se comparten | Un dato de configuración que baja por la rama | Estado vivo que muchas piezas leen y cambian |
| **Quién lee** | Quien lo inyecta | Cualquier descendiente | Quien se suscribe |
| **Quién escribe** | Cualquiera que llame | Solo quien pone el `Value` | Solo las acciones de la store |
| **¿Se comparte en toda la app?** | Sí, si es singleton | Solo en su rama | Sí, y con notificación |
| **Ejemplo** | Repositorio, `HttpClient` | Tema, idioma, datos de la pantalla | Cesta, sesión, chat en vivo |
| **Cuándo elegirlo** | Si no hay estado que notificar | Si el dato baja de arriba abajo | Si hay estado que grita "¡he cambiado!" |

📌 **Ejemplo real:** Un tablero de fábrica: los sensores (servicios) miden sin estado; el panel de planta (cascada) recibe la configuración de la línea; y el estado de las máquinas (store) se mira desde cinco pantallas a la vez y cambia sin que nadie lo pida.

> 💡 **Consejo:** si dudas, empieza por lo más pequeño que resuelva el problema: servicio, después cascada, store cuando de verdad haya estado compartido que cambia. La store montada para guardar el idioma de una pantalla es un elefante para un mosaicito.

## 12.8. Buenas prácticas

- **Una sola fuente de verdad**: si el dato está copiado en tres piezas, ya está roto
- **Lectura suscrita, escritura con acciones**: nadie toca el estado de la store directamente
- **Suscripción con su `Dispose`**: lo que se abre en `OnInitialized`, se cierra al desmontar
- **`IsFixed` cuando no cambia**: la cascada agradece los valores firmes
- **Persistir lo que importa, en su sitio**: base de datos para datos; almacenamiento del huésped para comodidades
- **Nada sensible en el navegador**: el almacenamiento del cliente es de lectura para scripts

## 12.9. Reto: una store central para tu cliente de Funkos

> Monta la pizarra de tu aplicación: una store que comparten piezas sin parentesco, con suscripciones limpias y recuerdo del estado tras la recarga.

### 12.9.1. Contexto

**Paso 0:** en papel, dibuja las tres piezas que necesitan el mismo dato (cabecera, listado y panel) y la store en medio, con las flechas de "lee" y "acción". El paquete es `System.Reactive` (lo tienes en la guía del punto 00) y el registro va en `Program.cs`.

### 12.9.2. Modelo de datos

| Dato de la store | Tipo | Quién lo lee | Quién lo escribe |
|---|---|---|---|
| `Favoritos` | `IObservable<int>` | Cabecera, listado, panel | Solo la acción `AñadirFavorito` |
| `Filtro` | `IObservable<string>` | Listado y buscador | Solo la acción `CambiarFiltro` |
| `RecordarFiltro` | `bool` | La store al arrancar | La persistencia en `localStorage` |

### 12.9.3. Retos

1. **En papel primero:** termina el dibujo de la store con sus lectores y sus acciones; eso va al README
2. Crea `CatalogoStore` con primaria constructor, un `BehaviorSubject<int>` de favoritos y otro `string` del filtro, con sus observables públicos y sus acciones como único camino de escritura
3. Regístrala como singleton en `Program.cs` e inyéctala en las tres piezas; comprueba con **F12** que al marcar un favorito en el listado, la cabecera y el panel se enteran **sin que ninguno sea padre del otro** y sin peticiones nuevas
4. Cada pieza se suscribe en `OnInitialized` y desuscribe en `Dispose`; comprueba con puntos de parada que al cambiar de pantalla la suscripción se cierra
5. Persiste el filtro en `localStorage` con el puente del punto 11 y comprueba que tras **F5** la lista vuelve filtrada, mientras el contador de favoritos (que es estado puro) vuelve a cero
6. Comprueba que ningún componente habla con otro con `EventCallback` para estos datos: todo pasa por la store
7. Comprueba que la página responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Escribe un test de la store (adelantándote al punto 17): crea la store, lanza una acción y comprueba el observable
- Añade a la store una acción `Limpiar` y comprueba que las tres piezas recuperan su valor inicial a la vez

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Dato sin parentesco** | Tres piezas necesitan lo mismo y ninguna es padre de otra: el problema del punto |
| **Cascada** | `CascadingValue` y `[CascadingParameter]` bajan datos sin que los intermedios se enteren |
| **Límites de la cascada** | Invisible en la firma, repinta de más y se enreda al crecer |
| **Store central** | Fuente única, lectura por suscripción y escritura por acciones |
| **Persistencia** | Base de datos para datos; almacenamiento del huésped para comodidades |
| **La elección** | Servicio si no hay estado, cascada si baja, store si hay estado que cambia |
| **Comprobado** | Tres piezas no emparentadas sincronizadas con un clic; suscripción cerrada en `Dispose`; filtro persistido que sobrevive a F5; cero `EventCallback` entre ellas; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto la interfaz se abre al mundo: servicios y repositorios de terceros, desde un avatar hasta un mapa, con sus claves, sus límites de uso y sus errores.
