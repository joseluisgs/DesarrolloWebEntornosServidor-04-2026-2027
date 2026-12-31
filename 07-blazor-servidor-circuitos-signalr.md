- [7. Blazor en el servidor: interactividad, circuitos y SignalR](#7-blazor-en-el-servidor-interactividad-circuitos-y-signalr)
  - [7.1. Cómo funciona la interactividad en el servidor](#71-cómo-funciona-la-interactividad-en-el-servidor)
  - [7.2. El circuito: vida de una sesión](#72-el-circuito-vida-de-una-sesión)
  - [7.3. SignalR: qué viaja en cada dirección](#73-signalr-qué-viaja-en-cada-dirección)
  - [7.4. Desconexiones, recargas y estado perdido](#74-desconexiones-recargas-y-estado-perdido)
  - [7.5. Coste y límites del modo servidor](#75-coste-y-límites-del-modo-servidor)
  - [7.6. Buenas prácticas](#76-buenas-prácticas)
  - [7.7. Reto: atiende tu cliente de Funkos desde el servidor](#77-reto-atiende-tu-cliente-de-funkos-desde-el-servidor)
    - [7.7.1. Contexto](#771-contexto)
    - [7.7.2. Mapa del circuito](#772-mapa-del-circuito)
    - [7.7.3. Retos](#773-retos)



# 7. Blazor en el servidor: interactividad, circuitos y SignalR

> 💡 **Punto de partida:** Abres el panel de seguimiento de un pedido y los datos se actualizan solos mientras miras, sin que la página se recargue y sin que hayas descargado ningún programa. Detrás de ese "solo" no hay magia: hay alguien atendiendo tus teclas en tiempo real, al otro lado del cable. ¿Quién es ese alguien, cuánto dura y qué pasa cuando se corta la conexión? En este punto desmontas el modo servidor: el circuito, lo que viaja por él y su factura.

En este punto aprenderás cómo la lógica se queda en el servidor mientras el navegador solo pinta, qué es un circuito y cuánto vive, qué mensajes suben y bajan por SignalR, qué ocurre cuando se corta la conexión o recargas, y cuándo compensa este modo y cuándo no.

**Objetivos de aprendizaje:**

- Explicar el recorrido de un clic en modo servidor: evento arriba, diferencia abajo
- Describir el circuito: qué guarda, cuándo nace, cuándo muere y qué es lo suyo
- Reconocer en la pestaña **Network** el tráfico de SignalR del modo servidor
- Anticipar qué estado sobrevive a una desconexión o a una recarga y qué no
- Elegir el modo servidor con su factura en la mano, no por costumbre

> 📝 **Nota:** seguimos con ProductosApp y con la decisión de modos del punto 2: aquí vemos por dentro lo que significa marcar una pantalla como `InteractiveServer`.

## 7.1. Cómo funciona la interactividad en el servidor

En modo servidor, el navegador no descarga tu programa: descarga la carcasa (el script de Blazor) y a partir de ahí la lógica corre en tu servidor. Cuando el usuario pulsa, el navegador solo avisa; el manejador se ejecuta en el servidor, calcula el nuevo marcado y le manda de vuelta solo lo que ha cambiado.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor

    Note over N,S: Primero: HTML con prerender
    S->>N: Página pintada + script de Blazor
    N->>S: Se abre la conexión SignalR
    Note over N,S: Después: la vida interactiva
    N->>S: El usuario pulsa un botón (evento)
    S->>S: Ejecuta el manejador en tu C#
    S->>S: Calcula la diferencia de marcado
    S-->>N: Solo lo que ha cambiado
    N->>N: El navegador lo aplica al DOM
```

La consecuencia práctica es doble. Para el usuario, la página responde al instante sin recargas; para ti, el punto de parada del depurador funciona igual que en cualquier aplicación de servidor, porque ahí es donde corre el código.

El modo servidor se enciende en dos sitios. El primero es la propia pieza: con `@rendermode InteractiveServer` le dices a Blazor dónde quiere vivir.

```razor
@* Pages/Contador.razor: la página que vive en el servidor *@
@page "/contador"
@rendermode InteractiveServer

<button class="btn btn-primary" @onclick="Sumar">Sumar</button>
<p role="status">Llevas @total pulsaciones</p>

@code {
    private int total;

    private void Sumar() => total++;
}
```

El segundo es el arranque, donde se registran los componentes interactivos y se declara el modo de render que van a usar:

```csharp
// Program.cs: aquí se enciende el modo servidor
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

// ... y aquí se le dice a la aplicación que los sirva así
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();
```

| | Lo que corre en el navegador | Lo que corre en el servidor |
|---|---|---|
| **Tu código C#** | No | Sí, todo |
| **El marco de Blazor** | Sí: escucha eventos y aplica cambios | Sí: calcula los cambios |
| **Estado de los componentes** | No vive ahí | Vive en la memoria del circuito |
| **Se puede ver en F12** | El HTML final, no tu lógica | Nada de F12: está en tu servidor |

📌 **Ejemplo real:** Twitch. El chat de un directo recibe mensajes de miles de espectadores y cada uno solo ve los suyos sin recargar: esa conversación viva de la interfaz con el servidor es exactamente el patrón que aquí montas con Blazor.

> ⚠️ **Advertencia:** "el servidor ejecuta" no significa que la petición termine. La primera respuesta es un HTML normal; después, la conexión sigue abierta y cada clic es un mensaje por ella. Si esperabas que cada acción fuera una petición HTTP nueva, este modo funciona al revés.

> 💡 **Consejo:** por eso el modo servidor es la puerta de entrada natural a la interactividad: no toca nada de tu cadena de publicación ni pesa nada en la descarga inicial; la primera pantalla llega igual de rápido que una estática.

## 7.2. El circuito: vida de una sesión

Lo que mantiene el servidor mientras el usuario está dentro se llama circuito. El circuito es una sesión viva: guarda las instancias de tus componentes, su estado y la conexión por la que hablan. No es una petición (que dura milisegundos) ni es la aplicación entera (que dura lo que el proceso): es el hueco de memoria de una persona dentro de tu app.

```mermaid
graph TD
    A["Llega la petición<br/>y se pinta con prerender"] --> B["Se abre el circuito<br/>nace la sesión"]
    B --> C["El usuario interactúa<br/>el circuito está activo"]
    C --> D{"¿Se corta?"}
    D -->|"No, sigue el usuario"| C
    D -->|"Sí: red o pestaña"| E["Circuito desconectado<br/>se aguarda un tiempo"]
    E -->|"Vuelve a tiempo"| F["Se reanuda<br/>con su estado"]
    E -->|"No vuelve"| G["El circuito se elimina<br/>SU ESTADO SE PIERDE"]
    C -->|"Se cierra la pestaña"| G

    style A fill:#607D8B,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#4CAF50,color:#fff
    style G fill:#f44336,color:#fff
```

Dos consecuencias que se olvidan hasta que duelen. La primera: **cada pestaña es un circuito**; abrir la aplicación en dos pestañas es tener dos sesiones con su estado independiente. La segunda: **la recarga de la página (F5) mata el circuito** y con él el estado de todos sus componentes.

> 📝 **Nota:** si vienes de la unidad anterior, cambia el alcance: en Razor Pages, `AddScoped` dura lo que la petición (milisegundos); en el modo servidor, lo escopeteado en el circuito dura lo que la sesión (minutos u horas). Es la misma palabra con otro reloj dentro.

📌 **Ejemplo real:** Tu banco online. Si dejas la sesión abierta un rato y vuelves, muchas veces te pide entrar otra vez: el circuito de tu sesión se ha ido por falta de actividad, y con él, todo lo que solo existía en él.

> 💡 **Truco:** pon un punto de parada en un manejador y ejecuta en modo depuración: verás saltar dentro de tu C# con la URL del navegador en la barra. Esa misma pantalla, en la pestaña **Sources** del navegador, no contiene tu lógica: ahí no hay nada que inspeccionar.

## 7.3. SignalR: qué viaja en cada dirección

El circuito viaja sobre SignalR, que a su vez se apoya en WebSocket cuando el camino lo permite (y si no, en las alternativas de reserva). Si el punto 18 de la unidad anterior te enseñó WebSocket y SignalR, esto es el mismo caño con otro contenido: aquí lo usa el propio marco de Blazor, sin que tú escribas ni un hub.

Lo que baja por la conexión:

| Baja al navegador | Cuándo |
|---|---|
| El HTML inicial con su prerender | Al abrir la página |
| **Lotes de render** con la diferencia de marcado | Tras cada manejador que cambia estado |
| Avisos del marco | Reconexión, errores, indicaciones de foco |
| Latidos de mantenimiento | Para que nadie corte lo que sigue vivo |

Lo que sube:

| Sube al servidor | Cuándo |
|---|---|
| Eventos de interfaz | Clic, teclado, texto cambiado |
| Respuestas del navegador | A lo que pidió el marco |
| Latidos de mantenimiento | Para mantener el circuito |

📌 **Ejemplo real:** El marcador de un partido en vivo. La lectura es la misma que aquí: el servidor manda solo el marcador que ha cambiado, no el estadio entero.

> 🔧 **Truco:** con **F12** en la pestaña **Network**, filtrando por **WS**, verás la conexión abierta y los mensajes pasando: son pequeños y constantes. Si un clic no pinta nada, mira ahí primero: o el mensaje no sube, o la diferencia que baja viene vacía.

> 📝 **Nota:** lo que NO viaja es tu código ni tus datos completos: viajan eventos y diferencias. La lógica se queda en el servidor, que es también una ventaja de seguridad: en el navegador no hay nada que descompilar.

## 7.4. Desconexiones, recargas y estado perdido

La vida del circuito depende del cable, y el cable se corta: wifi que cambia, móvil que se mueve, portátil que se duerme. El marco lo vive como una desconexión temporal: intenta reconectar y, si lo consigue a tiempo, retoma el circuito con su estado; si tarda demasiado, el circuito muere y el estado se pierde.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor (el circuito)

    N->>S: Tráfico normal del circuito
    Note over N: Se corta la red
    N--xS: Se cae la conexión
    Note over N,S: El marco muestra el aviso<br/>de reconexión de la plantilla
    N->>S: Intento de reconexión...
    alt Vuelve a tiempo
        N->>S: Conexión recuperada
        Note over S: El circuito sigue con su estado
    else No vuelve
        Note over S: El circuito se elimina
        Note over N: Al volver, la pagina arranca<br/>con estado nuevo: CIRCUITO NUEVO
    end
```

La plantilla de .NET 11 ya trae montado el aviso: el componente `ReconnectModal.razor` aparece mientras el marco intenta reconectar y se retira cuando vuelve. Está colgado en la maqueta, sin que tú hagas nada:

```razor
@* App.razor: el aviso de reconexión viene de serie *@
<body>
    <Routes />
    <ReconnectModal />
    <script src="_framework/blazor.web.js"></script>
</body>
```

Lo que no trae de serie es memoria extra: **recargar la página (F5) siempre es un circuito nuevo**.

| Situación | ¿Sobrevive? |
|---|---|
| Estado de los componentes tras F5 | No: circuito nuevo, cero componentes |
| Estado de los componentes tras una desconexión corta | Sí, si el circuito se recupera |
| Datos guardados en tu repositorio o base de datos | Sí: el servidor sigue vivo |
| La dirección (URL) del navegador | Sí: la página se vuelve a pedir igual |
| Lo que solo vivía en la memoria del circuito | No, salvo que lo persistas |

> ⚠️ **Advertencia:** el error número uno de este modo es tratar la memoria del circuito como si fuera base de datos. Si un dato importa, se guarda en su sitio (repositorio, fichero, base de datos) y el componente lo vuelve a pedir al arrancar.

📌 **Ejemplo real:** WhatsApp Web cuando cambias de wifi. Un momento de aviso de reconexión y, si la caída es corta, el chat sigue donde estaba; si te quedas desconectado mucho rato, al volver la aplicación arranca de cero.

> 📝 **Nota:** Desde .NET 10 hay persistencia del estado del circuito para los casos en los que este debe sobrevivir a un reinicio del servidor. Es un salvavidas para aplicaciones existentes, no una licencia para dejar datos sueltos en memoria.

El circuito también sabe esperar. Cuando nadie toca nada, el marco puede **pausar** el circuito para no seguir gastando recursos, y .NET 11 deja colgarte de ese momento con el manejador `onCircuitPausing` dentro de `Blazor.start`: recibe un `AbortSignal` y te da la ocasión de guardar lo que no vive por binding (un canvas, una conexión WebRTC, lo que sea) antes de que la pausa se consume. Si abortas la señal, la pausa se cancela y el circuito sigue vivo. Como exige arrancar Blazor con tu propio `Blazor.start`, el script de la carcasa pasa a llevar `autostart="false"`:

```html
<script src="_framework/blazor.web.js" autostart="false"></script>
<script>
  Blazor.start({
    circuit: {
      circuitHandlers: [{
        onCircuitPausing: async (signal) => {
          const canvas = document.getElementById("drawing-canvas");
          if (canvas) localStorage.setItem("canvasData", canvas.toDataURL());
        }
      }]
    }
  });
</script>
```

Lo que guarda aquí JavaScript no es un sustituto de la base de datos: es el trozo de estado que, sin este aviso, se perdería con la pausa.

Cuando algo falla en este modo, casi siempre es una de estas cuatro. La tabla es para pegarla en la pared:

| Síntoma | Causa probable | Dónde mirar |
|---|---|---|
| El botón no responde y no hay error en la consola | El evento no sube: no hay circuito o no hay modo interactivo | **F12** → **Network** → **WS** |
| Tras **F5** desaparece el contador | El estado vivía en el circuito y el circuito es nuevo | Diseño del estado, no el código del botón |
| Aparece el aviso de reconexión y no se va | La caída dura más que la paciencia del marco | Estado de la red y logs del servidor |
| El cambio se ve en una pestaña y no en la otra | Son dos circuitos: cada pestaña, su sesión | Pestañas abiertas del navegador |

## 7.5. Coste y límites del modo servidor

Cada circuito abierto ocupa memoria en el servidor mientras dure, y mientras dure, también mantiene un hilo de conversación con el navegador. Esa es la factura: no se paga al cargar (la descarga es mínima), se paga mientras la gente está dentro.

```mermaid
graph TD
    A["Cada pestaña abierta"] --> B["Un circuito en el servidor"]
    B --> C["Instancias de componentes<br/>y su estado"]
    B --> D["Una conexión SignalR<br/>todavía abierta"]
    C --> E["Memoria ocupada<br/>MIENTRAS DURE"]
    D --> E
    E --> F["Cuanta más gente dentro,<br/>más factura"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#9C27B0,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
```

| El modo servidor es tu elección cuando... | Cuidado cuando... |
|---|---|
| Hay pocos usuarios simultáneos y mucha lógica | Esperas miles de visitantes anónimos a la vez |
| Es una aplicación interna o de administración | El contenido es sobre todo lectura pública |
| La lógica no debe salir del servidor | El usuario está en redes lentas y movedizas |
| Quieres depurar cliente y servidor juntos | No puedes garantizar estabilidad de red |

📌 **Ejemplo real:** El panel de administración de una tienda online. Pocos usuarios, mucha lógica y datos que no deben salir: ahí el modo servidor es la casa correcta; mientras tanto, el catálogo público puede seguir estático (punto 2). Mismo proyecto, dos decisiones.

> 💡 **Para el examen:** la pregunta típica es qué diferencia el modo servidor del modo cliente. La respuesta corta: en el servidor no baja el programa, la lógica y el estado viven en un circuito por usuario, y se paga en memoria mientras dure la sesión; en el cliente baja el programa una vez y después trabaja solo.

> ⚠️ **Advertencia:** cuando esta arquitectura crece y necesitas varias instancias del servidor, las conexiones tienen que llegar siempre a la misma instancia (sesiones pegajosas): sin eso, un usuario con dos pestañas en servidores distintos no comparte nada. Se planifica antes, no después del incidente.

## 7.6. Buenas prácticas

- **La memoria del circuito no es base de datos**: si un dato importa, se guarda en su sitio y se vuelve a pedir
- **Cada pestaña, un circuito**: no des por hecho que dos ventanas comparten estado
- **Diseña para la desconexión**: aviso de reconexión visible y arranque limpio si el circuito se cayó
- **Mira el cable antes que el código**: **F12** → **WS** te dice si el mensaje subió o bajó
- **Saca del circuito lo que no necesita estar**: lo que solo se lee, en fichero o base de datos
- **Piensa el escalado pronto**: crecer a varias instancias pide sesiones pegajosas

## 7.7. Reto: atiende tu cliente de Funkos desde el servidor

> Monta tus pantallas en modo servidor, observa el circuito en vivo con las herramientas del navegador, y compruebas de primera mano qué estado sobrevive y qué estado se va.

### 7.7.1. Contexto

**Paso 0:** en papel, dibuja el circuito de tu cliente: qué estado vive dentro del circuito (el de tus componentes) y qué estado vive fuera, en el repositorio. Después, la plantilla `blazor` con `-int Server` y la guía del punto 00.

### 7.7.2. Mapa del circuito

| Estado | ¿Dónde vive? | ¿Sobrevive a F5? | ¿Sobrevive a una caída corta? |
|---|---|---|---|
| Contador o filtro de un componente | Memoria del circuito | No | Sí, si el circuito se recupera |
| Lista del repositorio en memoria | Proceso del servidor | Sí, mientras el proceso viva | Sí |
| Dirección (URL) que has pedido | El navegador | Sí | Sí |
| Texto que lleva tecleado el usuario | Componente, luego servidor | No | Según el circuito |

### 7.7.3. Retos

1. **En papel primero:** termina la tabla anterior con tu propio estado y pega ese dibujo en el README del proyecto
2. Crea o rehaz el proyecto con `dotnet new blazor -int Server` y comprueba que tus pantallas llevan `@rendermode InteractiveServer`
3. Ejecuta y abre **F12** → **Network** → **WS**: comprueba que hay una conexión abierta y que al pulsar un botón suben y bajan mensajes **sin que se pida un documento nuevo**
4. Pon un punto de parada en el manejador de un botón y ejecuta en modo depuración: comprueba que el salto ocurre en el servidor, y con **F12** → **Sources** comprueba que tu lógica C# no aparece en el navegador
5. Crea un estado volátil en una pantalla (un contador con su botón) y una lista que venga del repositorio en memoria; pulsa **F5** y comprueba que el contador se pierde mientras la lista vuelve a estar (el proceso del servidor seguía ahí)
6. Corta la red (modo avión o cambio de wifi) diez segundos, vuelve y observa el aviso de reconexión de la plantilla; anota en el README si tu pantalla recuperó su contador
7. Comprueba que la página responde **200** y que la consola del navegador está sin errores

**Puntos extra:**

- Investiga la persistencia de estado del circuito y haz que el contador del paso 5 sobreviva a una recarga; anota en el README qué te ha costado y qué implica
- Abre la aplicación en dos pestañas y comprueba que cada una tiene su contador: dos circuitos, dos sesiones

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Interactividad en el servidor** | El navegador avisa, la lógica corre en el servidor y solo vuelven las diferencias |
| **Circuitos** | La sesión viva de cada visita: guarda componentes y estado mientras dure la conexión |
| **SignalR por debajo** | Eventos que suben, lotes de render que bajan y latidos en las dos direcciones |
| **Desconexiones** | Reconexión a tiempo con estado; si se pasa, circuito nuevo y estado fuera |
| **Coste** | No se paga al cargar: se paga en memoria por cada circuito abierto |
| **Comprobado** | Conexión **WS** visible y sin documentos nuevos; punto de parada saltando en el servidor; F5 pierde el contador y mantiene el repositorio; aviso de reconexión observado; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto damos la vuelta: el navegador baja el programa y trabaja solo, con su arranque, su descarga, su consumo de APIs y su modo sin conexión.
