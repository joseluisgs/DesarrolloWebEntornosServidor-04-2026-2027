- [13. Servicios y repositorios de terceros en la interfaz](#13-servicios-y-repositorios-de-terceros-en-la-interfaz)
  - [13.1. Mashups: qué son y de dónde viene el término](#131-mashups-qué-son-y-de-dónde-viene-el-término)
  - [13.2. Llamar a una API externa desde un componente](#132-llamar-a-una-api-externa-desde-un-componente)
  - [13.3. Varias fuentes en la misma pantalla](#133-varias-fuentes-en-la-misma-pantalla)
  - [13.4. Caso AulaChat: avatares de DiceBear](#134-caso-aulachat-avatares-de-dicebear)
  - [13.5. Claves, límites de uso y CORS](#135-claves-límites-de-uso-y-cors)
  - [13.6. Un mapa dentro de la interfaz](#136-un-mapa-dentro-de-la-interfaz)
  - [13.7. Inicio de sesión con cuenta externa](#137-inicio-de-sesión-con-cuenta-externa)
  - [13.8. Buenas prácticas](#138-buenas-prácticas)
  - [13.9. Reto: abre tu cliente de Funkos a los servicios de terceros](#139-reto-abre-tu-cliente-de-funkos-a-los-servicios-de-terceros)
    - [13.9.1. Contexto](#1391-contexto)
    - [13.9.2. Mapa de fuentes](#1392-mapa-de-fuentes)
    - [13.9.3. Retos](#1393-retos)



# 13. Servicios y repositorios de terceros en la interfaz

> 💡 **Punto de partida:** Estás mirando un anuncio de alquiler: el mapa con la casa marcada, el barrio con su índice de seguridad, los transportes cercanos y el precio estimado de la luz. Cuatro empresas distintas detrás de esa pantalla, y tú solo ves una. Eso era un mashup cuando se inventó el término y sigue siendo el pan de cada día. En este punto aprendes a pedirle datos a quien no es tuyo sin que tu interfaz se despiste.

En este punto aprenderás qué es un mashup, a llamar a APIs externas con sus claves y sus tiempos de espera, a componer varias fuentes sin que un fallo tire la pantalla, a verlo hecho con los avatares de DiceBear, a guardar claves y respetar límites y CORS, a montar un mapa dentro de un componente y a entrar con una cuenta externa.

**Objetivos de aprendizaje:**

- Explicar qué es un mashup y de dónde viene el término
- Llamar a una API de terceros con tiempo de espera y manejo de errores
- Componer varias fuentes en una pantalla con fallos parciales controlados
- Integrar un servicio real (DiceBear) con su estrategia de respaldo
- Gestionar claves, límites de peticiones y CORS con criterio
- Montar un mapa con una librería de terceros desde un componente
- Describir el flujo de inicio de sesión con cuenta externa

> 📝 **Nota:** seguimos con ProductosApp: las fuentes de este punto añaden avatares, mapas y datos de terceros a su catálogo sin dejar de ser suyo.

## 13.1. Mashups: qué son y de dónde viene el término

Un mashup es una pantalla compuesta con datos que salen de sitios distintos. El término viene de la música: el mashup original mezclaba dos canciones en una, y la web del medio de los años 2000 le robó la palabra para describir las páginas que combinaban, por ejemplo, el mapa de Google con un listado propio.

```mermaid
graph TD
    A["Tu pantalla:<br/>el anuncio de la casa"] --> B["Tus datos<br/>el anuncio y su precio"]
    A --> C["Tercero 1<br/>el mapa"]
    A --> D["Tercero 2<br/>la seguridad del barrio"]
    A --> E["Tercero 3<br/>el transporte cercano"]
    B --> F["Una sola interfaz<br/>que el usuario no descompone"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#2196F3,color:#fff
```

Lo que define a un buen mashup no es cuántas fuentes tiene, sino que **el usuario no distinga de dónde sale cada cosa**. Ese ocultamiento es el contrato de diseño: si un tercero se cae, la pantalla se degrada con elegancia y no se rompe, que es el asunto del apartado 13.3.

📌 **Ejemplo real:** Una web de viajes: el vuelo de una aerolínea, el hotel de una cadena, el clima de un servicio meteorológico y el mapa de otro, todo en una misma ficha de reserva que parece de una sola empresa.

> 💡 **Consejo:** antes de pegarte con una API de tercero, responde dos preguntas: ¿qué pasa si mañana deja de existir? y ¿qué pasa si responde lento? Si no tienes las dos respuestas escritas, no tienes integración, tienes una esperanza.

## 13.2. Llamar a una API externa desde un componente

Llamar a un tercero es como tu `HttpClient` de siempre con tres diferencias: la dirección es ajena, el tiempo de espera es obligatorio y el error no es tuyo pero lo tienes que explicar tú. Esta es la forma canónica dentro de un componente:

```razor
@* El componente que pide datos a un tercero *@
@inject HttpClient Http

@if (estado is Estado.Cargando) { <p><em>Preguntando al tercero...</em></p> }
else if (estado is Estado.Error) { <p class="aviso">@aviso</p> }
else if (datos is not null) { <p>@datos.Resumen</p> }

@code {
    private ClimaExterno? datos;
    private Estado estado = Estado.Cargando;
    private string? aviso;

    protected override async Task OnInitializedAsync()
    {
        // El tiempo de espera es parte del diseño, no un adorno
        Http.Timeout = TimeSpan.FromSeconds(5);

        try
        {
            datos = await Http.GetFromJsonAsync<ClimaExterno>(
                "https://api.ejemplo.com/v1/clima?ciudad=madrid");
            estado = Estado.ConDatos;
        }
        catch (HttpRequestException)
        {
            estado = Estado.Error;
            aviso = "El servicio del clima no contesta; la tienda sigue funcionando.";
        }
        catch (TaskCanceledException)
        {
            estado = Estado.Error;
            aviso = "El servicio del clima tarda demasiado.";
        }
    }

    private enum Estado { Cargando, ConDatos, Error }
}
```

Las reglas del oficio, todas heredadas del punto 8.3 y agravadas aquí: los tres estados (cargando, dato, error), el tiempo de espera puesto a propósito y el error traducido a tu idioma, no a la traza de errores del tercero.

> ⚠️ **Advertencia:** un tercero puede fallar a las tres de la mañana de un sábado. Si tu pantalla depende de que conteste, la pantalla depende de un horario que no controlas: siempre con estado de error y siempre con un plan B visible.

📌 **Ejemplo real:** Wikipedia. Su API se puede consultar sin claves ni registro, y por eso es el clásico para aprender: le pides un artículo a un servicio tuyo, y la pantalla aprende a vivir con la respuesta y con el silencio de otro.

## 13.3. Varias fuentes en la misma pantalla

Cuando la pantalla es un mashup de verdad, las peticiones se lanzan juntas y cada fuente cae por su lado. `Task.WhenAll` lanza las peticiones en paralelo, y la comprobación de errores se hace fuente a fuente: que un tercero se caiga no debe impedir que se vean los demás.

```mermaid
graph TD
    A["La pantalla pide<br/>tres fuentes a la vez"] --> B["Fuente A:<br/>avatares"]
    A --> C["Fuente B:<br/>clima"]
    A --> D["Fuente C:<br/>mapa"]
    B --> E["Cada una con su<br/>cargando, dato y error"]
    C --> E
    D -->|"esta vez, caída"| F["Reserva el hueco<br/>CON AVISO, SIN ROMPER"]
    E --> G["La pantalla se compone<br/>con lo que ha llegado"]
    F --> G

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#4CAF50,color:#fff
```

| Regla del mashup | Cómo se cumple |
|---|---|
| **Paralelismo** | `Task.WhenAll` con las peticiones lanzadas juntas |
| **Fallo por fuente** | Cada fuente con su `try` y su estado de error |
| **Degradación elegante** | El hueco de la fuente caída lleva aviso y no vacío |
| **Sin esperas en cascada** | No se pide B después de A si A y B no se necesitan |

📌 **Ejemplo real:** El tablero de Google: si la capa de tráfico no carga, el mapa y los negocios siguen ahí con un cartelito. Una fuente mala paga la cuenta; las demás no.

> 💡 **Consejo:** dibuja en papel las fuentes antes de programarlas: qué datos vienen de cada una y qué se ve si falta. Ese dibujo es la mitad del diseño de la pantalla.

## 13.4. Caso AulaChat: avatares de DiceBear

El cliente de clase no tiene fotos de usuario: pide sus avatares a DiceBear, que los dibuja a partir de un nombre. El servicio es público (sin claves), determinista (la misma semilla, el mismo dibujo) y su URL es una sola línea:

```text
https://api.dicebear.com/10.x/adventurer/svg?seed=Ana
```

Y como todo tercero, puede no contestar o tardar, así que el componente trae su respaldo: si la imagen falla, se pintan las iniciales del usuario.

```razor
@* Components/Avatar.razor: el tercero con su plan B *@
@if (!fallado)
{
    <img src="@url" alt="Avatar de @Nick" @onerror="MarcarFallo" class="avatar" />
}
else
{
    <span class="iniciales">@Iniciales</span>
}

@code {
    [Parameter] public string Nick { get; set; } = "";

    private bool fallado;
    private string url => $"https://api.dicebear.com/10.x/adventurer/svg?seed={Nick}";
    private string Iniciales => Nick.Length >= 2 ? Nick[..2].ToUpper() : Nick.ToUpper();

    private void MarcarFallo() => fallado = true;
}
```

📌 **Ejemplo real:** AulaChat. Cada lista de usuarios muestra avatares de DiceBear con las iniciales de respaldo: si el servicio se cae o el colegio filtra el dominio, la lista sigue siendo legible.

> 💡 **Truco:** la semilla determinista es un detalle de oro para tus pruebas: el avatar de "Ana" es siempre el mismo, así que puedes comparar el HTML pintado sin capturas distintas cada vez.

> ⚠️ **Advertencia:** el `onerror` de la imagen es JavaScript: en prerender no hay navegador que avise, así que el respaldo se activa cuando la imagen ya viva en el cliente. Un SVG pintado por un tercero también puede traer sorpresas: si la imagen es decorativa, deja el `alt` vacío; si identifica a alguien, descríbela.

## 13.5. Claves, límites de uso y CORS

Tres frontales de seguridad que viajan juntos: dónde guardas las claves, cuánto te deja pedir el tercero y qué tiene que permitir su servidor para que tu navegador le llegue.

**Claves.** Una clave en el código es una clave en el repositorio, y el repositorio se copia. El orden correcto:

| Dónde vive la clave | Veredicto |
|---|---|
| En el código fuente | Nunca |
| En el repositorio (cualquier fichero) | Nunca |
| `user-secrets` o variables de entorno (desarrollo) | Correcto |
| En tu servidor y de ahí al tercero | El sitio correcto de verdad |

**Límites.** Los servicios públicos cuantifican peticiones: te dan cuatro buenas y después te contestan **429**. Lo viste en la unidad anterior como castigo de tu propia API; ahora lo respetas también cuando eres cliente de otro: no martillear al tercero, guardar en caché lo que se pueda y tener un estado preparado para el 429.

**CORS.** Si tu navegador llama a otro dominio, el tercero tiene que autorizarlo enviando sus cabeceras CORS; si no lo hace, la petición se corta en tu navegador aunque el servicio esté perfecto. Y cuando el tercero no pone claves ni CORS, la respuesta es la de siempre: pasa por tu servidor.

```mermaid
graph LR
    A["Tu navegador"] -->|"camino directo:<br/>clave en el cliente<br/>y CORS del tercero"| B["API de terceros"]
    A -->|"camino correcto<br/>para lo sensible"| C["Tu API<br/>la clave vive aquí"]
    C -->|"de servidor a servidor:<br/>sin CORS, sin clave expuesta"| B

    style A fill:#607D8B,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#2196F3,color:#fff
```

📌 **Ejemplo real:** Cualquier app con inicio de sesión con Google: tu navegador nunca ve la clave secreta de la aplicación; hace la petición a tu servidor y el canje con Google ocurre entre servidores.

> 💡 **Consejo:** la pregunta "¿esta clave puede estar en el navegador?" tiene una sola respuesta correcta: no. Si el tercero exige clave y va al navegador, falta una capa: tu servidor.

## 13.6. Un mapa dentro de la interfaz

Un mapa es el mashup por excelencia: una librería de terceros con vida propia, montada en un hueco de tu componente y actualizada desde C#. El recorrido completo usa lo de los puntos 00 (LibMan), 11 (módulo e interop) y 05 (estado en vivo).

```bash
# La librería del mapa, con LibMan (punto 00)
libman install leaflet@1.9.4 --provider cdnjs --destination wwwroot/lib/leaflet
```

```javascript
// wwwroot/js/mapa.js: tu módulo, la frontera del mapa (punto 11)
let mapa = null;

export function crear(id, lat, lon) {
    mapa = L.map(id).setView([lat, lon], 13);
    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        attribution: "© OpenStreetMap"
    }).addTo(mapa);
}

export function centrar(lat, lon) {
    if (mapa) mapa.setView([lat, lon]);
}

export function redimensionar() {
    if (mapa) mapa.invalidateSize();
}
```

El componente lo crea en `OnAfterRender(primerPintado)` y lo mueve cuando cambia tu estado, con la misma idea de siempre: JavaScript dibuja, C# decide. El detalle propio del mapa es el tamaño: si el hueco crece o se contrae (menú que se cierra, ventana que cambia), hay que avisar con `redimensionar()`; sin ese aviso, el mapa se queda con el tamaño viejo y la cuadrícula no cuadra.

📌 **Ejemplo real:** Cualquier web de inmobiliarias: el mapa central se reencuadra al mover el filtro de precio, y si cierras el menú lateral, el mapa se estira en lugar de quedarse a medias.

> ⚠️ **Advertencia:** los mosaicos del mapa son peticiones a un tercero como cualquier otra: caen, tienen límite y llevan atribución obligatoria. Lo del apartado 13.5 aplica aquí al pie de la letra.

## 13.7. Inicio de sesión con cuenta externa

Entrar con Google o con GitHub es contratar a un tercero como notario de identidades: tu aplicación no comprueba la contraseña, recibe una credencial del tercero. El flujo es siempre el mismo, y es puro correo certificado entre tres actores.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Tu aplicación
    participant T as El tercero (Google, GitHub)

    U->>A: Pulsa "Entrar con Google"
    A->>T: Redirección con tu cliente_id
    T->>U: "¿Permites que esta app acceda?"
    U-->>T: Sí, con su cuenta
    T->>A: Vuelve con un código (callback)
    A->>T: Canjea el código (de servidor a servidor)
    T-->>A: Token: este es el usuario
    A->>U: Sesión abierta en tu app
```

En ASP.NET Core el canje lo monta el propio framework, con el paquete de cada proveedor: los datos de la aplicación (cliente y secreto) viven en la configuración del servidor, nunca en la interfaz.

```csharp
// Program.cs: el proveedor externo, con sus claves en la configuración
builder.Services.AddAuthentication()
    .AddGoogle(op =>
    {
        op.ClientId = config["Google:ClientId"]!;
        op.ClientSecret = config["Google:ClientSecret"]!;
    });
```

📌 **Ejemplo real:** Cualquier web con "Entrar con Google": en ningún momento Google te enseña tu contraseña a la web, ni la web ve la contraseña de Google; las dos solo se ponen de acuerdo en que eres tú.

> 💡 **Consejo:** el flujo completo (redirección, consentimiento y canje) es cosa del servidor: en una aplicación puramente de cliente, la clave secreta no puede vivir contigo. La pieza de interfaz de esto (qué ve el usuario identificado) es el oficio del punto 16.

> 📝 **Nota:** un "tercero" de identidad es también un tercero de datos: si tu aplicación se cae, la gente no puede entrar; y si el tercero se cae, tampoco. Siempre deja el camino de entrada con usuario y contraseña propios como alternativa.

## 13.8. Buenas prácticas

- **Un plan B por cada fuente**: cargando, dato y error, y el error en tu idioma
- **Tiempo de espera siempre**: cinco segundos con criterio valen más que un minuto colgado
- **La clave, en el servidor**: si va al navegador, ya no es una clave
- **Respeta los 429**: guarda en caché lo que puedas y deja descansar al tercero
- **Degradar, no romper**: el hueco de la fuente caída, con aviso y con lo demás en pie
- **Atribución y licencias**: el mapa, el avatar y el dato de terceros llevan su crédito

## 13.9. Reto: abre tu cliente de Funkos a los servicios de terceros

> Convierte tu cliente en un mashup honesto: avatares de un tercero con respaldo, una fuente externa con tiempo de espera y sus claves donde tienen que estar.

### 13.9.1. Contexto

**Paso 0:** en papel, dibuja tus fuentes: qué pantalla pide a cada tercero, qué ve el usuario si esa fuente falla y dónde vive cada clave. La guía de comandos es la del punto 00 y los puentes, los del punto 11.

### 13.9.2. Mapa de fuentes

| Fuente | Para qué | Sin claves | Si falla |
|---|---|---|---|
| DiceBear | Avatar de cada figura o usuario | Sí | Iniciales en su lugar |
| API externa con datos | Ficha complementaria (clima, año, tendencia) | No | Aviso en su hueco |
| Mapa (Leaflet + OpenStreetMap) | Ubicación de la tienda o del evento | Sí | Hueco con mensaje |

### 13.9.3. Retos

1. **En papel primero:** termina el mapa de fuentes con sus fallos previstos; eso va al README
2. Monta el componente `Avatar` con DiceBear y su respaldo de iniciales; comprueba con **F12** → **Network** que la petición sale a `api.dicebear.com` y que la imagen se pinta
3. Corta el acceso a ese dominio (o apunta a una URL rota) y comprueba que aparecen las iniciales y que **no hay error en consola**: el respaldo es parte del diseño
4. Añade una segunda fuente externa con sus tres estados y su tiempo de espera; comprueba que al caerse ella, el resto de la pantalla sigue en pie con su aviso
5. Guarda la clave de tu fuente con clave en `user-secrets` (o en la configuración del servidor) y comprueba en el repositorio que no hay ni un rastro de ella
6. Observa la respuesta del tercero en **Network**: si devuelven **429**, comprueba que tu interfaz lo traduce en su aviso; si no lo hacen, documenta en el README su límite público
7. Monta el mapa con LibMan y su módulo, y comprueba que al cambiar de tamaño del hueco (abrir o cerrar el menú) llamas a `redimensionar()` y la cuadrícula sigue cuadrada
8. Comprueba que la pantalla responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Añade el inicio de sesión con cuenta externa en tu servidor con `AddGoogle` y sus claves en configuración; comprueba que el flujo vuelve a tu aplicación con el usuario identificado (y anota el paso en el punto 16)
- Escribe el flujo del 13.7 como prueba de humo en el README: qué se ve en cada paso y qué compruebas

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Mashup** | Una pantalla con datos de orígenes distintos que el usuario no descompone |
| **API externa** | Igual que la tuya, pero ajena: tiempo de espera, tres estados y error traducido |
| **Fuentes en paralelo** | `Task.WhenAll`, fallo por fuente y degradación elegante |
| **Claves y CORS** | La clave vive en el servidor; el CORS lo autoriza el tercero o pasas por ti |
| **Mapa** | Librería con LibMan, módulo ES con interop y `redimensionar()` en el hueco |
| **Cuenta externa** | Flujo de redirección y canje entre servidores; la contraseña nunca pasa por tu app |
| **Comprobado** | Avatar con petición en **Network** y respaldo probado; fuente caída sin romper; clave fuera del repositorio; mapa cuadrado tras redimensionar; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto la misma interfaz sale del navegador: una biblioteca de componentes que se monta en varias casas, con lo que cada huésped aporta y lo que sobrevive al cambio.
