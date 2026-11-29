- [17. Pruebas y depuración de componentes](#17-pruebas-y-depuración-de-componentes)
  - [17.1. Qué tiene sentido probar en un componente](#171-qué-tiene-sentido-probar-en-un-componente)
  - [17.2. Montar un componente y comprobar su salida](#172-montar-un-componente-y-comprobar-su-salida)
  - [17.3. Simular eventos y servicios falsos](#173-simular-eventos-y-servicios-falsos)
  - [17.4. Pruebas de la store](#174-pruebas-de-la-store)
  - [17.5. Los tres frentes de depuración](#175-los-tres-frentes-de-depuración)
  - [17.6. Manejo de errores con ErrorBoundary](#176-manejo-de-errores-con-errorboundary)
  - [17.7. Errores típicos de renderizado y de parámetros](#177-errores-típicos-de-renderizado-y-de-parámetros)
  - [17.8. Buenas prácticas](#178-buenas-prácticas)
  - [17.9. Reto: prueba tu cliente de Funkos como se prueba de verdad](#179-reto-prueba-tu-cliente-de-funkos-como-se-prueba-de-verdad)
    - [17.9.1. Contexto](#1791-contexto)
    - [17.9.2. Plan de tests](#1792-plan-de-tests)
    - [17.9.3. Retos](#1793-retos)



# 17. Pruebas y depuración de componentes

> 💡 **Punto de partida:** Un equipo de fútbol no se entrena mirando el partido: se entrena repitiendo las jugadas sueltas hasta que salen solas. Con los componentes pasa igual: los pruebas montados, aislados, disparando sus botones, sin abrir ni un navegador. En este punto montas el banco de pruebas de tus piezas y aprendes a mirar dentro cuando algo se porta mal.

En este punto aprenderás qué tiene sentido probar en un componente, a montarlo con bUnit y comprobar su salida, a disparar eventos con servicios falsos, a probar la store, a depurar en los tres frentes (servidor, navegador y escritorio), a atrapar errores con `ErrorBoundary` y a reconocer los tropiezos típicos de renderizado.

**Objetivos de aprendizaje:**

- Decidir qué se prueba de un componente y qué se deja fuera
- Montar componentes con bUnit, disparar sus eventos y comprobar su marcado
- Poner servicios falsos por delante antes de renderizar
- Probar una store: acción, observable y suscripción
- Depurar en cada casa: servidor, navegador y huésped de escritorio
- Encerrar una rama frágil en un `ErrorBoundary` con su recuperación
- Diagnosticar los errores clásicos de renderizado y de parámetros

> 📝 **Nota:** seguimos con ProductosApp: las pruebas de este punto son de sus componentes, sus stores y sus formularios, y el proyecto de tests va al lado de la solución, como en las unidades anteriores.

## 17.1. Qué tiene sentido probar en un componente

Un componente tiene tres partes (punto 03), y lo que se prueba es su comportamiento: qué pinta ante un estado, qué hace cuando le llega un evento y qué avisa al recibir un parámetro. Lo que no se prueba es lo que ya prueban otros: el estilo lo mira el ojo, el navegador lo prueba el navegador y de la librería de terceros se encarga quien la mantiene.

| Tiene sentido probarlo | Se deja fuera |
|---|---|
| Que un estado pinta su marcado esperado | Los colores, tamaños y tipografías |
| Que un clic cambia el estado y repinta | La librería de terceros (mapa, editor) |
| Que los parámetros y eventos hacen su contrato | El renderizado pixel a pixel |
| Que con datos vacíos no se rompe | La interop real con JavaScript (se simula) |
| Las acciones y notificaciones de la store | El HTML que genera un Tag Helper de servidor |

```mermaid
graph LR
    A["Le pasas datos<br/>o le disparas un evento"] --> B["El componente<br/>se renderiza en memoria"]
    B --> C["Compruebas<br/>su marcado y su estado"]
    C --> D{"¿Cumple?"}
    D -->|"Sí"| E["Test en verde"]
    D -->|"No"| F["Falla antes<br/>que el usuario"]

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#f44336,color:#fff
```

📌 **Ejemplo real:** AulaChat. Sus tests no comprueban el color de la burbuja del mensaje: comprueban que al enviar un mensaje, la lista lo muestra y el campo se limpia. Comportamiento, no apariencia.

> 💡 **Consejo:** la prueba que vale es la que falla cuando rompes la cosa. Si tu test sigue en verde tras borrar el método que prueba, no prueba nada: bórralo.

## 17.2. Montar un componente y comprobar su salida

La herramienta es bUnit, un motor que monta tu componente en memoria, sin navegador, y te deja buscar en su marcado. El proyecto de tests es un NUnit de siempre, con el paquete `bunit` al lado.

```bash
# El banco de pruebas de la biblioteca (guía del punto 00)
dotnet new nunit -n FunkosUi.Test
dotnet add package bunit
dotnet add package FluentAssertions
```

```csharp
// ContadorTests.cs: montar, pulsar, comprobar
using Bunit;
using FluentAssertions;
using NUnit.Framework;

namespace FunkosUi.Test;

[TestFixture]
public class ContadorTests : TestContext
{
    [Test]
    public void Boton_DespuesDePulsar_MuestraElNumero()
    {
        // Arrange: se monta el componente en memoria
        var cut = RenderComponent<Contador>();

        // Act: se dispara su evento como lo haría el usuario
        cut.Find("button").Click();

        // Assert: se mira lo que ha quedado pintado
        cut.Find("p").TextContent.Should().Contain("1");
    }
}
```

Los tres gestos de bUnit son siempre los mismos: `RenderComponent<T>` para montar, `Find` para buscar dentro del marcado y las extensiones de disparo (`Click`, `Change`) para actuar. Y si el componente necesita parámetros, se le pasan al montarlo:

```csharp
// Un componente que exige sus datos de entrada
var cut = RenderComponent<TarjetaProducto>(
    Parameter(nameof(TarjetaProducto.Producto), productoDePrueba));
```

📌 **Ejemplo real:** En AulaChat, las suites montan componentes completos (lista de mensajes, caja de entrada) sobre una store falsa y comprueban lo que se pinta: cien pruebas en segundos, sin abrir la aplicación.

> 🔧 **Truco:** si un test falla, imprime `cut.Markup`: el marcado completo que quedó pintado es la mejor pista de qué fue mal, y ahorra media hora de mirar la plantilla a ojo.

## 17.3. Simular eventos y servicios falsos

Para que el componente no dependa de la red ni de la base de datos, los servicios se ponen por delante antes de montarlo: el contenedor de servicios de bUnit es el mismo de la aplicación, con implementaciones falsas.

```csharp
// Arrange: un repositorio falso, a mano o con Moq
var repo = new Mock<IRepositorioProductos>();
repo.Setup(r => r.ObtenerTodos()).Returns(listaDePrueba);
Services.AddSingleton(repo.Object);

var cut = RenderComponent<ListadoProductos>();

// El componente pidió su repositorio y recibió el falso
cut.FindAll("li").Should().HaveCount(listaDePrueba.Count);
```

El mismo trato para el navegador: bUnit trae su propio `IJSRuntime` de mentira, para que la interop del punto 11 no toque un navegador de verdad en las pruebas; si tu componente llama a una función y no preparas su respuesta, la prueba te avisa.

| Falso | Para qué |
|---|---|
| Repositorio o servicio con Moq o a mano | Datos de entrada sin red |
| Store falsa en su sitio | Probar componentes sin levantar toda la app |
| `JSInterop` de bUnit | Interop simulada, sin navegador |

📌 **Ejemplo real:** El cliente de clase guarda una store falsa entera (`StoreFalsa`) para sus pruebas de componentes: los tests que pintan listas se ejecutan contra una store que obedece a la prueba y no al servidor. El truco es delicioso: se prueba el consumidor con un productor de mentira perfectamente educado.

> ⚠️ **Advertencia:** el falso debe parecerse al contrato, no a la implementación: si cambias el comportamiento real del servicio y tus falsos no se enteran, tus tests seguirán verdes mintiendo. Los falsos se escriben contra la interfaz, que es lo único que el componente usa.

## 17.4. Pruebas de la store

La store (punto 12) es lógica pura: se prueba sin componentes y sin navegador. El patrón es el de siempre: se lanza una acción, se observa lo que notifica y se comprueba.

```csharp
[TestFixture]
public class CatalogoStoreTests
{
    [Test]
    public void AñadirFavorito_NotificaElNuevoContador()
    {
        // Arrange
        var store = new CatalogoStore();
        var recibidos = new List<int>();
        using var suscripcion = store.Favoritos.Subscribe(v => recibidos.Add(v));

        // Act
        store.AñadirFavorito();
        store.AñadirFavorito();

        // Assert: lo que han visto los suscritos
        recibidos.Should().Equal(1, 2);
    }
}
```

📌 **Ejemplo real:** AulaChat prueba sus stores (`ChatStore`, `SesionStore`) por separado: se lanza una acción de conexión o de envío y se comprueba el observable que consumen todas las pantallas. Es donde está el comportamiento de la aplicación, así que es donde más sale a cuenta probar.

> 💡 **Consejo:** suscríbete a los observables de la store en la prueba y libera la suscripción con `using`: una prueba que deja suscripciones vivas contamina a la siguiente.

## 17.5. Los tres frentes de depuración

Cuando un test no basta y hay que mirar dentro, cada casa tiene su ventana de diagnóstico: el servidor, el navegador y el escritorio no se depuran igual.

```mermaid
graph TD
    A{"¿Dónde corre<br/>lo que falla?"} -->|"Modo servidor"| B["El servidor:<br/>punto de parada en el manejador<br/>y salida del proceso"]
    A -->|"Navegador"| C["El navegador:<br/>consola, Network y Sources"]
    A -->|"Escritorio"| D["El escritorio:<br/>depurador de .NET<br/>sin F12"]
    B --> E["La misma verdad:<br/>qué línea ejecutó<br/>y qué llegó a pintarse"]
    C --> E
    D --> E

    style A fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#4CAF50,color:#fff
```

| Frente | Dónde miras | Para qué |
|---|---|---|
| **Servidor** | Punto de parada + salida del proceso | Ver la lógica y lo que viaja |
| **Navegador** | **F12**: consola, **Network**, **Sources** | Ver errores de JavaScript, peticiones y el HTML final |
| **Escritorio** | Depurador de .NET, ventana de salida | La misma lógica, sin F12 que eche |

📌 **Ejemplo real:** Diagnóstico por casa en AulaChat: su cliente de navegador manda los avisos a la consola del navegador, y su ventana de escritorio, a un fichero de salida, porque un `.exe` no tiene consola que mirar. Un mismo problema, dos ventanas distintas.

> 💡 **Consejo:** el orden de ataque no cambia: primero el test (para acotar), después el punto de parada (para ver) y solo al final mirar el HTML del navegador con F12, que es el sitio más lejos de tu lógica.

## 17.6. Manejo de errores con ErrorBoundary

Algún día una pieza va a fallar (un dato nulo, un tercero caído), y la pregunta es si se lleva por delante la pantalla entera o solo su rama. La respuesta es el `ErrorBoundary`: un componente que envuelve una zona, atrapa lo que falle dentro y ofrece algo entendible.

```razor
@* La zona arriesgada, con su salida de emergencia *@
<ErrorBoundary @ref="limite">
    <ChildContent>
        <GraficoRiesgoso />
    </ChildContent>
    <ErrorContent>
        <p class="aviso">El gráfico no se ha podido pintar.</p>
        <button @onclick="Reintentar">Reintentar</button>
    </ErrorContent>
</ErrorBoundary>

@code {
    private ErrorBoundary? limite;

    private void Reintentar() => limite?.Recover();
}
```

```mermaid
graph LR
    A["Un error dentro de la zona"] --> B["El ErrorBoundary<br/>lo atrapa"]
    B --> C["La rama pinta<br/>su ErrorContent"]
    C --> D["El usuario pulsa<br/>Recover()"]
    D --> E["La zona vuelve<br/>a intentarlo"]

    style A fill:#f44336,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#2196F3,color:#fff
    style E fill:#4CAF50,color:#fff
```

📌 **Ejemplo real:** Cualquier web que lleva gráficos de terceros: cuando el gráfico de las recomendaciones no puede pintarse, la ficha del producto sigue entera con un cartelito en su hueco. Ese cartelito es un `ErrorBoundary` haciendo su trabajo.

> 📝 **Nota:** el `ErrorBoundary` protege contra errores de renderizado y de manejadores de su rama, pero no convierte un fallo en éxito: `Reintentar` vuelve a intentarlo, y si el dato sigue mal, volverá el cartelito. Para errores de red, el estado de error de tu interfaz (punto 8.3) sigue siendo mejor visto por el usuario.

> ⚠️ **Advertencia:** no envuelvas la aplicación entera en un único `ErrorBoundary`: serías un hospital con una sola habitación. Zona arriesgada por zona arriesgada, que es para lo que sirve.

## 17.7. Errores típicos de renderizado y de parámetros

Estos cuatro tropiezos causan la mayoría de las llamadas de "que no funciona". La tabla es para tenerla abierta mientras programas:

| Síntoma | Causa probable | Cómo se arregla |
|---|---|---|
| El componente pinta vacío o nulo | Parámetro olvidado o `null` en la plantilla | `EditorRequired`, valores por defecto y defensa en `@if` |
| La pantalla se pinta sin parar | Estado cambiado dentro de `OnAfterRender` | El estado cambia en manejadores, no tras pintar |
| Un clic no dispara nada | Sin modo interactivo en esa pantalla | `@rendermode` o modo de la página (punto 2) |
| El estado "se va de la fila" al reordenar | Lista sin `@key` | La clave por elemento (punto 04.6) |
| La suscripción llega dos veces | Falta el `Dispose` o se suscribe en el pintado | Suscribir en `OnInitialized`, desuscribir en `Dispose` |

📌 **Ejemplo real:** AulaChat vivió uno de estos en sus propias carnes: un evento asíncrono tardío que llegaba después de que la conexión ya se había recuperado, dejando un estado fantasma que cerraba la sesión siguiente. El diagnóstico fue el de siempre: reproducir, punto de parada y mirar el orden de los eventos.

> 🔧 **Truco:** si la pantalla se repinta sin parar, busca primero quién cambia estado fuera de un manejador; y si un dato no llega, imprime el `Markup` del test: el hueco vacío suele decir el nombre del parámetro que olvidaste.

## 17.8. Buenas prácticas

- **Prueba comportamiento, no apariencia**: estado y avisos dentro; el CSS, al ojo
- **Monta siempre con falsos**: red y base de datos fuera del banco de pruebas
- **Contra la interfaz, no contra la clase**: los falsos se escriben sobre el contrato
- **Las stores, primero**: donde está la lógica, ahí sale a cuenta probar
- **Tres frentes, un orden**: test, punto de parada y F12, en ese orden
- **Zona arriesgada, su `ErrorBoundary`**: y su `Reintentar`, no un salvavidas global

## 17.9. Reto: prueba tu cliente de Funkos como se prueba de verdad

> Monta el proyecto de pruebas de tu biblioteca, escribe las pruebas que importan y encierra lo frágil en su `ErrorBoundary`.

### 17.9.1. Contexto

**Paso 0:** en papel, lista las piezas y su comportamiento observable (qué pinta y qué avisa) antes de escribir un solo test. El proyecto de tests es un NUnit con `bunit` al lado de la solución.

### 17.9.2. Plan de tests

| Pieza | Qué se prueba | Con qué falso |
|---|---|---|
| `TarjetaFunko` | Pinta nombre y `badge`; el botón sube el aviso | Datos de prueba |
| `ListadoFunkos` | Pinta una lista por cada dato; vacío, mensaje | Repositorio falso |
| `CatalogoStore` | Acción → observable notificado | Ninguno: lógica pura |
| Formulario de alta | Envío válido dispara, inválido no | Ninguno |
| `GraficoRiesgoso` | Falla → `ErrorContent` → `Reintentar` | Servicio que lanza excepción |

### 17.9.3. Retos

1. **En papel primero:** termina el plan de tests de la tabla con tus piezas reales; eso va al README
2. Crea el proyecto de pruebas con `dotnet new nunit`, añade `bunit`, `FluentAssertions` y `Moq`, y referencia tu biblioteca; comprueba que `dotnet test` arranca en verde con un test de humo
3. Escribe el test de `TarjetaFunko`: `RenderComponent`, un clic con `Find("button").Click()` y aserción sobre lo pintado; comprueba que falla si rompes la plantilla a propósito y que vuelve a verde al arreglarla
4. Escribe el test del listado con el repositorio falso inyectado en `Services` antes de montar; comprueba que con lista vacía se ve el mensaje y no una excepción
5. Escribe los tests de la store (acción y observable) sin componentes; comprueba que pasan con `dotnet test` en segundos
6. Envuelve la pieza más frágil en un `ErrorBoundary`, haz que su servicio falle en la prueba y comprueba que se pinta el `ErrorContent` y que `Reintentar` vuelve a pintar
7. Practica los tres frentes: con un punto de parada en el servidor, la consola en el navegador y la salida del escritorio, depura el mismo fallo (un parámetro olvidado) en cada casa y anota en el README qué ventaja te dio cada una

**Puntos extra:**

- Añade una prueba con interop simulada de bUnit para el componente que copia al portapapeles del punto 11
- Mide la cobertura de tu biblioteca con `dotnet test --collect:"XPlat Code Coverage"` y anota el porcentaje en el README

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Qué se prueba** | Comportamiento: estado, eventos y contratos de parámetros; no el estilo |
| **bUnit** | `RenderComponent`, `Find` y sus disparos: montar, actuar, comprobar |
| **Falsos** | Servicios y stores de mentira puestos antes de montar; contra la interfaz |
| **Stores** | Lógica pura: acción, observable y suscripción, sin navegador |
| **Tres frentes** | Servidor con depurador, navegador con F12, escritorio con salida |
| **`ErrorBoundary`** | Atrapa la rama, pinta su `ErrorContent` y se recupera con `Recover` |
| **Comprobado** | `dotnet test` en verde con el plan completo; test que falla al romper la plantilla; ErrorContent apareciendo y recuperando; fallo depurado en los tres frentes con nota en el README |

**¿Qué viene después?**

En el siguiente punto la aplicación deja de ir bien por casualidad: cómo medir dónde se pintan cosas de más y qué palancas existen para que la interfaz pese y responda menos.
