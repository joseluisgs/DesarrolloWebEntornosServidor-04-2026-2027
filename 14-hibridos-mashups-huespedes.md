- [14. Aplicaciones híbridas y mashups: la misma interfaz en varios huéspedes](#14-aplicaciones-híbridas-y-mashups-la-misma-interfaz-en-varios-huéspedes)
  - [14.1. Qué significa híbrido en esta unidad](#141-qué-significa-híbrido-en-esta-unidad)
  - [14.2. La biblioteca de componentes compartida](#142-la-biblioteca-de-componentes-compartida)
  - [14.3. Qué aporta cada huésped: recursos, servicios y configuración](#143-qué-aporta-cada-huésped-recursos-servicios-y-configuración)
  - [14.4. Decisiones que sobreviven al cambio de huésped](#144-decisiones-que-sobreviven-al-cambio-de-huésped)
  - [14.5. Buenas prácticas](#145-buenas-prácticas)
  - [14.6. Reto: saca la interfaz de tu cliente de Funkos a una biblioteca compartida](#146-reto-saca-la-interfaz-de-tu-cliente-de-funkos-a-una-biblioteca-compartida)
    - [14.6.1. Contexto](#1461-contexto)
    - [14.6.2. Mapa de la biblioteca](#1462-mapa-de-la-biblioteca)
    - [14.6.3. Retos](#1463-retos)



# 14. Aplicaciones híbridas y mashups: la misma interfaz en varios huéspedes

> 💡 **Punto de partida:** Teams se abre en el navegador, en el programa de escritorio y en el móvil, y en los tres escribes en el mismo canal con la misma apariencia. Nadie mantiene tres programas: mantiene una interfaz y tres ventanas para abrirla. ¿Cómo se consigue eso con lo que ya sabes? En este punto separamos lo que se comparte de lo que cada casa aporta, que es la pregunta que abre el bloque de las aplicaciones híbridas.

En este punto aprenderás a no confundir híbrido con WebAssembly, a separar la biblioteca de componentes compartida de sus huéspedes, a ver qué aporta y qué lee cada contenedor, y a reconocer las decisiones que sobreviven enteras al cambio de casa.

**Objetivos de aprendizaje:**

- Distinguir el híbrido (huésped propio) del cliente WebAssembly (navegador)
- Extraer la interfaz a una biblioteca de componentes y montarla desde varios proyectos
- Señalar qué aporta cada huésped: ficheros, servicios y configuración
- Decidir qué código sobrevive al cambio de casa y qué código es de cada casa
- Reconocer el patrón de servicios intercambiables tras la interfaz compartida

> 📝 **Nota:** seguimos con ProductosApp: su catálogo, sus stores y sus formularios van a pasar a ser una biblioteca que varias casas montan.

## 14.1. Qué significa híbrido en esta unidad

Primero, las palabras, porque se mezclan. **WebAssembly** es la lógica corriendo en el navegador (punto 8). **Híbrido** es la misma interfaz de .NET corriendo en un huésped que no es un navegador: un programa de escritorio, una aplicación de dispositivo, con un control que pinta los componentes dentro de su ventana. Las dos cosas comparten biblioteca; el continente, no.

| | Cliente WebAssembly | Aplicación híbrida |
|---|---|---|
| **Dónde corre** | En el navegador | En un huésped propio (escritorio, dispositivo) |
| **Quién lo abre** | Una dirección web | Un programa instalado |
| **El pintor de los componentes** | El marco de Blazor en la página | Un control del sistema (`BlazorWebView`) |
| **Sin red** | Con PWA (punto 8.5) | Funciona, es su estado natural |
| **Lo que comparten** | La misma biblioteca de componentes | La misma biblioteca de componentes |

Y el mashup del punto 13 no se le parece en nada: el mashup mezcla **datos** de varios orígenes en una pantalla; el híbrido monta **la misma interfaz** en varios contenedores. Son dos oficios distintos que conviven en el título de este punto porque las aplicaciones completas suelen usar los dos.

```mermaid
graph TD
    A["La biblioteca de componentes<br/>UN SOLO CÓDIGO"] --> B["Huésped navegador<br/>dirección web"]
    A --> C["Huésped escritorio<br/>ventana de Windows"]
    A --> D["Huésped dispositivo<br/>app instalada"]
    B --> E["La misma pantalla<br/>en las tres casas"]
    C --> E
    D --> E

    style A fill:#9C27B0,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#607D8B,color:#fff
```

📌 **Ejemplo real:** Spotify. Su aplicación de escritorio y su versión web se parecen porque comparten forma de trabajar y decisiones de interfaz, y cada una vive en su continente. Ese "parecerse" es exactamente lo que aquí convertimos en código.

> ⚠️ **Advertencia:** el error conceptual del punto es llamar híbrido a la WebAssembly porque "también es de cliente". Híbrido es salir del navegador: si el continente es un navegador, no es híbrido, es cliente.

> 💡 **Consejo:** la pregunta que ordena el bloque es siempre la misma: ¿qué parte de mi interfaz no depende de la casa en la que viva? Esa parte es la biblioteca; el resto, el huésped.

## 14.2. La biblioteca de componentes compartida

La pieza central es una biblioteca de clases de Razor (RCL): un proyecto con componentes `.razor` que no arranca solo, sino que otros proyectos referencian. Ya la creaste en el punto 00 con `dotnet new razorclasslib`; ahora toca decidir qué entra dentro.

```text
FunkosUi/                      la biblioteca compartida
├── Componentes/               listados, tarjetas, formularios
│   ├── ListadoFunkos.razor
│   └── TarjetaFunko.razor
├── State/                     las stores compartidas
│   └── CatalogoStore.cs
├── Models/                    modelos y validaciones
└── wwwroot/                   estilos y scripts de las piezas
FunkosUi.Web/                  el huésped del navegador
FunkosUi.Wpf/                  el huésped de escritorio
```

Lo que entra en la biblioteca es lo que no pregunta en qué casa está; lo que no entra, vive en cada huésped:

| Vive en la biblioteca | Vive en cada huésped |
|---|---|
| Componentes, stores y modelos | El arranque (`Program.cs` o `App.xaml.cs`) |
| Validaciones y mappers | La configuración de esa casa |
| Estilos de los componentes | Los servicios que el huésped aporta |
| Lo que pide servicios por interfaz | Las implementaciones de esos servicios |

```mermaid
graph LR
    subgraph Antes
    A["Proyecto web único<br/>componentes, arranque y configuración juntos"]
    end
    subgraph Despues
    B["FunkosUi<br/>componentes, stores y estilos"]
    C["FunkosUi.Web<br/>huésped del navegador"]
    D["FunkosUi.Wpf<br/>huésped de escritorio"]
    end
    A -.->|"se parte en dos"| B
    A -.->|"se parte en dos"| C
    C -->|"referencia"| B
    D -->|"referencia"| B

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

La biblioteca es un proyecto de verdad, con su fichero de proyecto y su configuración de la casa, pero sin punto de entrada: no arranca sola, la arrancan otros.

```xml
<!-- FunkosUi/FunkosUi.csproj: la biblioteca, sin arranque propio -->
<Project Sdk="Microsoft.NET.Sdk.Razor">
    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
        <Nullable>enable</Nullable>
        <ImplicitUsings>enable</ImplicitUsings>
    </PropertyGroup>
</Project>
```

El huésped la referencia con `ProjectReference`, y a partir de ese momento sus componentes se escriben como si fueran suyos: la plantilla no sabe que hay dos proyectos por medio.

```xml
<!-- FunkosUi.Web/FunkosUi.Web.csproj: el huésped la referencia -->
<ItemGroup>
    <ProjectReference Include="..\FunkosUi\FunkosUi.csproj" />
</ItemGroup>
```

```razor
@* FunkosUi.Web/Components/Pages/Catalogo.razor: la pieza vive en la biblioteca *@
@page "/catalogo"

<h1>Catálogo</h1>

<ListadoFunkos />
```

📌 **Ejemplo real:** AulaChat. Su biblioteca `Client.Blazor.Components` contiene las componentes, las stores (`State/`) y hasta su hoja de estilos; el navegador y la ventana de Windows la referencian y ninguno de los dos la modifica.

> 💡 **Consejo:** si dentro de la biblioteca aparece un `if` que pregunta "¿estoy en el navegador o en el escritorio?", has metido código de huésped en la biblioteca: sácalo y conviértelo en un servicio que el huésped registre.

## 14.3. Qué aporta cada huésped: recursos, servicios y configuración

La biblioteca comparte la interfaz; cada huésped aporta lo suyo en tres frentes: sus ficheros, sus servicios y su configuración. Ningún huésped es igual a otro en esos tres puntos, y por eso el código que los toca no puede ser común.

| Frente | Navegador | Escritorio (punto 15) |
|---|---|---|
| **Quién arranca** | `Program.cs` con `WebAssemblyHostBuilder` | `App.xaml.cs` al crear la ventana |
| **Sus ficheros** | `wwwroot` propio + `_content/...` de la biblioteca | `wwwroot` del proyecto + `_content/...` |
| **Su configuración** | `wwwroot/appsettings.json` | Fichero en el directorio del programa |
| **Sus servicios** | `HttpClient` con la URL de la API | `HttpClient` con la URL de la red local |
| **Almacenamiento** | `localStorage` del navegador | Un fichero en el equipo |

El patrón que hace todo esto elegante es el de las **interfaces intercambiables**: la biblioteca pide una capacidad (`ILocalStorageService`, `IProveedorDeDatos`) y cada huésped registra su implementación. El componente no sabe ni pregunta.

```csharp
// El huésped del navegador: implementación con el almacenamiento del navegador
builder.Services.AddSingleton<ILocalStorageService, LocalStorageService>();

// El huésped de escritorio: la misma interfaz, otra implementación
servicios.AddSingleton<ILocalStorageService, FileStorageService>();
```

Y el otro lado de la moneda, que es el que vive en la biblioteca: el componente solo pide, nunca implementa. No sabe si detrás hay un navegador o un fichero, y no quiere saberlo.

```razor
@* En la biblioteca: solo pide la capacidad, no de dónde viene *@
@inject ILocalStorageService Almacenamiento

<button class="btn btn-outline-secondary" @onclick="Recordar">Recordar este filtro</button>

@code {
    private async Task Recordar()
        => await Almacenamiento.SetItemAsync("ultimo-filtro", "guitarra");
}
```

📌 **Ejemplo real:** AulaChat. Su `SesionStore` pide `ILocalStorageService`; en el navegador le responden con JavaScript, y en la ventana de Windows con un fichero en el equipo. La store, idéntica en las dos casas, ni se entera.

> 📝 **Nota:** las variables de entorno y las URLs también son de cada huésped: la app de navegador habla con su API pública por HTTPS; la de escritorio, con su servidor de red local. Misma interfaz, dos direcciones, y ambas en la configuración de su casa.

## 14.4. Decisiones que sobreviven al cambio de huésped

La recompensa de separar bien es esta lista: decisiones que escribes una vez y funcionan en todas las casas.

| Sobrevive al cambio de casa | Es de cada casa |
|---|---|
| La plantilla, el estado y los eventos de cada componente | Cómo se arranca la aplicación |
| Las reglas de validación del modelo | La configuración y las URLs |
| Las stores y su lógica de acciones | La implementación de almacenamiento |
| Los formularios y sus mensajes | Los ficheros que solo esa casa sirve |
| El enrutador y sus pantallas | Cómo se publica (web estática, programa) |
| Las llamadas a servicios por interfaz | Quién implementa esos servicios |

```mermaid
graph TD
    A["La biblioteca pide<br/>ILocalStorageService"] --> B{"¿Quién responde?"}
    B -->|"En el navegador"| C["LocalStorageService<br/>JavaScript y localStorage"]
    B -->|"En el escritorio"| D["FileStorageService<br/>un fichero en el equipo"]
    C --> A
    D --> A

    style A fill:#9C27B0,color:#fff
    style B fill:#607D8B,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

📌 **Ejemplo real:** El modo oscuro de una aplicación de varias casas: la decisión "qué tema está activo" vive en la store compartida, y dónde se guarda al cerrar es cosa de cada huésped: el navegador en su almacén, el escritorio en su fichero.

> ⚠️ **Advertencia:** el espejismo del bloque es creer que "si comparte la interfaz, comparte todo". Los ficheros de configuración, los servicios de red y la publicación nunca se comparten: escribirlos en la biblioteca es meter los pies de un huésped en los zapatos de otro.

> 💡 **Consejo:** el contrato de la biblioteca son sus interfaces. Si las diseñas bien, añadir una tercera casa es escribir su arranque y registrar sus servicios: la interfaz no se toca.

## 14.5. Buenas prácticas

- **Biblioteca primero**: si una pieza no pregunta por su casa, va a la biblioteca
- **Cero preguntas de huésped dentro**: ningún `if` de plataforma en componentes ni en stores
- **Capacidades como interfaz**: la biblioteca pide; el huésped, implementa y registra
- **Configuración en cada casa**: URL, claves y rutas, en el fichero de su contenedor
- **Prueba la biblioteca sola**: si solo funciona con un huésped montado, la biblioteca no es compartida
- **Nombres de proyecto que digan de quién es**: `.Components` (compartido), `.Web` y `.Wpf` (huéspedes)

## 14.6. Reto: saca la interfaz de tu cliente de Funkos a una biblioteca compartida

> Extrae tus componentes y tu store a una biblioteca de componentes y comprueba que tu aplicación web la usa desde fuera, con sus ficheros y sus servicios a cuestas.

### 14.6.1. Contexto

**Paso 0:** en papel, dibuja las dos cajas (biblioteca y huésped) y reparte tus piezas actuales entre ellas antes de mover nada. La plantilla de la biblioteca es la del punto 00 y el huésped, tu cliente web de los puntos anteriores.

### 14.6.2. Mapa de la biblioteca

| Pieza | Vive en la biblioteca | Vive en el huésped |
|---|---|---|
| `ListadoFunkos`, `TarjetaFunko`, formularios | Sí | |
| `CatalogoStore` y modelos | Sí | |
| Estilos de los componentes | Sí, en su `wwwroot` | |
| Arranque y `HttpClient` | | Sí |
| Configuración (URL de la API) | | Sí, en su `appsettings.json` |
| Implementación de almacenamiento | La interfaz, sí | La implementación, sí |

### 14.6.3. Retos

1. **En papel primero:** termina el reparto de piezas entre cajas; ese dibujo va al README
2. Crea la biblioteca con `dotnet new razorclasslib -n FunkosUi` y móvele los componentes, la store y los modelos; comprueba que la solución compila sin referencias rotas
3. Haz que el proyecto web la referencie con `ProjectReference` y comprueba que la aplicación funciona idéntica a antes (las mismas pantallas, las mismas **200**)
4. Comprueba con **F12** → **Network** que el CSS de los componentes llega por la dirección `_content/FunkosUi/...`: sus ficheros los sirve el huésped con el nombre de la biblioteca
5. Escribe en la biblioteca una interfaz de almacenamiento (por ejemplo, `ISesionLocal`), implementa en el huésped su versión de navegador y comprueba que la store de la biblioteca funciona sin importar de quién es la implementación
6. Comprueba que en la biblioteca no hay ni una pregunta por la plataforma: ni `#if`, ni lecturas directas de `localStorage`, ni URLs escritas a mano
7. Comprueba que la consola del navegador está sin errores y que la portada responde **200**

**Puntos extra:**

- Crea un segundo huésped mínimo (una nueva aplicación `blazorwasm` en otra carpeta) que referencie la misma biblioteca y comprueba que la misma lista de figuras se pinta en las dos casas
- Documenta en el README qué decidiste que NUNCA entrará en la biblioteca y por qué

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Híbrido** | La misma interfaz de .NET en un huésped que no es navegador; no confundir con WebAssembly |
| **RCL** | La biblioteca de componentes: componentes, stores, modelos y estilos compartidos |
| **Aporta cada huésped** | Sus ficheros, sus servicios y su configuración; nada de eso se comparte |
| **Interfaz intercambiable** | La biblioteca pide capacidades; cada huésped implementa y registra |
| **Lo que sobrevive** | Interfaz, lógica y validación; el arranque, la config y la publicación, no |
| **Comprobado** | Biblioteca referenciada con la app idéntica; CSS por `_content/FunkosUi/...`; almacenamiento por interfaz implementado en el huésped; cero preguntas de plataforma en la biblioteca; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto ese huésped de escritorio cobra forma: montamos la ventana de Windows con `BlazorWebView` y la biblioteca entra a formar parte de un programa instalado.
