- [16. Autenticación y autorización en componentes](#16-autenticación-y-autorización-en-componentes)
  - [16.1. De Identity a los componentes: el estado que baja](#161-de-identity-a-los-componentes-el-estado-que-baja)
  - [16.2. Mostrar contenido según el usuario](#162-mostrar-contenido-según-el-usuario)
  - [16.3. Proteger rutas y pedir política](#163-proteger-rutas-y-pedir-política)
  - [16.4. Tokens para el cliente que vive sin sesión en el servidor](#164-tokens-para-el-cliente-que-vive-sin-sesión-en-el-servidor)
  - [16.5. Buenas prácticas](#165-buenas-prácticas)
  - [16.6. Reto: identifica a quien entra en tu cliente de Funkos](#166-reto-identifica-a-quien-entra-en-tu-cliente-de-funkos)
    - [16.6.1. Contexto](#1661-contexto)
    - [16.6.2. Mapa de accesos](#1662-mapa-de-accesos)
    - [16.6.3. Retos](#1663-retos)



# 16. Autenticación y autorización en componentes

> 💡 **Punto de partida:** Entras con tu cuenta en la web de una tienda y, sin decirle nada a cada pantalla, todas saben quién eres: la cabecera enseña tu nombre, el panel de administración aparece solo para empleados y si tecleas la dirección de ese panel sin entrar, te devuelve al login. Esa "todas saben quién eres" es lo que este punto monta dentro de los componentes: cómo llega el usuario identificado hasta cualquier rama de la interfaz y qué hace cada pieza con esa información.

En este punto aprenderás cómo el Identity de la unidad anterior llega a tus componentes, a mostrar contenido distinto por usuario o rol sin condiciones escritas a mano, a proteger las rutas para quien teclea las direcciones, y qué camino usa el cliente que vive sin sesión en el servidor.

**Objetivos de aprendizaje:**

- Explicar cómo baja el estado de autenticación hasta cualquier componente
- Mostrar u ocultar contenido con `AuthorizeView` según usuario, rol o política
- Proteger rutas con `AuthorizeRouteView` y `@attribute [Authorize]`
- Distinguir la sesión por cookie del token para cliente sin sesión
- Guardar y usar un token en un cliente WebAssembly con sus riesgos escritos

> 📝 **Nota:** seguimos con ProductosApp: el alta de producto pasa a ser de empleados y la cabecera, a saludar por su nombre a quien haya entrado. El Identity lo montaste en la unidad anterior; aquí se asoma a la interfaz.

## 16.1. De Identity a los componentes: el estado que baja

Identity resuelve quién es el usuario (su identidad, sus roles, sus claims); el problema de este punto es de reparto: esa información vive en el servidor, y tus componentes están por todas partes. La pieza que lo resuelve es el estado de autenticación, que baja en cascada por el árbol de la aplicación.

```mermaid
graph TD
    A["Identity (unidad anterior)<br/>usuarios, roles, claims"] --> B["AuthenticationState<br/>quién es, qué tiene"]
    B --> C["CascadingAuthenticationState<br/>el estado baja en cascada"]
    C --> D["AuthorizeView de la cabecera"]
    C --> E["Página protegida"]
    C --> F["Menú con permisos"]

    style A fill:#2196F3,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#607D8B,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#4CAF50,color:#fff
```

En la carcasa de la aplicación, el envoltorio es este, y solo aparece cuando hay autenticación configurada:

```razor
@* Components/App.razor: el estado envuelve al enrutador *@
<CascadingAuthenticationState>
    <Router AppAssembly="typeof(Program).Assembly"
            NotFoundPage="typeof(Pages.NotFound)">
        @* ... Found y RouteView, como siempre ... *@
    </Router>
</CascadingAuthenticationState>
```

A partir de ahí, cualquier componente puede preguntar quién es, con dos caminos: `AuthorizeView` (apartado siguiente, el de no escribir condiciones) o inyectando el proveedor de estado y pidiendo su `AuthenticationState`.

📌 **Ejemplo real:** Tu banco, tras el login: cada una de sus pantallas sabe tu nombre sin que se lo pases tú, porque la sesión resuelve el "quién eres" una vez y el estado llega a todas partes.

> 💡 **Consejo:** el estado de autenticación es solo eso, estado: quién es y qué tiene. La decisión de qué hace con eso en cada pantalla es de autorización, y es el asunto de los apartados siguientes.

> ⚠️ **Advertencia:** que un componente sepa quién eres no lo protege: ocultar un botón con `AuthorizeView` no impide nada, solo adorna. Lo que impide es la ruta protegida y, sobre todo, el servidor; la interfaz se entera para servir mejor, no para dar permiso.

## 16.2. Mostrar contenido según el usuario

El `AuthorizeView` es el componente que pinta una cosa a un rol y otra a otro sin que escribes una sola condición `if`: recibe el estado en cascada y abre sus huecos `Authorized`, `NotAuthorized` y `Authorizing`.

```razor
@* La cabecera que saluda a quien sea *@
<AuthorizeView>
    <Authorized>
        <span>Hola, @context.User.Identity?.Name</span>
        <a href="salir">Salir</a>
    </Authorized>
    <NotAuthorized>
        <a href="entrar">Entrar con tu cuenta</a>
    </NotAuthorized>
    <Authorizing>
        <span>Comprobando quién eres...</span>
    </Authorizing>
</AuthorizeView>
```

Y cuando el filtro es de rol o de política, la propia etiqueta lo lleva:

```razor
@* Solo para quien tenga el rol o la política que se pida *@
<AuthorizeView Roles="Administrador" Context="usuario">
    <Authorized>
        <a href="productos/alta">Alta de producto</a>
        <p>Sesión de @usuario.User.Identity?.Name</p>
    </Authorized>
    <NotAuthorized>
        <p>Esta zona es para el personal de la tienda.</p>
    </NotAuthorized>
</AuthorizeView>
```

| Atributo del `AuthorizeView` | Para qué |
|---|---|
| `Roles="..."` | Uno de estos roles (separados por coma) |
| `Policy="..."` | La política concreta que montaste en el servidor |
| `Context="..."` | El nombre con el que llamas al usuario dentro de sus huecos |

📌 **Ejemplo real:** El panel de una tienda. El botón de "Dar de baja stock" no aparece para el cliente que navega, y sí para el empleado que entra con su cuenta: la misma cabecera, dos pintados distintos, sin un solo `if` a mano.

> 💡 **Consejo:** `AuthorizeView` para adornar la interfaz y `@attribute [Authorize]` o el servidor para proteger de verdad. Los dos juntos: el usuario ve lo que le toca y no entra donde no debe.

## 16.3. Proteger rutas y pedir política

Ahora lo importante: alguien teclea la dirección a mano. La defensa no está en la cabecera: está en el enrutador, que es quien decide si esa pantalla se pinta. La pieza es `AuthorizeRouteView`, que sustituye al `RouteView` de siempre y consulta la autorización antes de montar la página.

```razor
@* Components/Routes.razor: el enrutador con candado *@
<CascadingAuthenticationState>
    <Router AppAssembly="typeof(Program).Assembly"
            NotFoundPage="typeof(Pages.NotFound)">
        <Found Context="routeData">
            <AuthorizeRouteView RouteData="routeData"
                                DefaultLayout="typeof(Layout.MainLayout)">
                <NotAuthorized>
                    @* Ni autorizado: al login, con la vuelta anotada *@
                    <RedirectToLogin />
                </NotAuthorized>
                <Authorizing>
                    <p>Comprobando credenciales...</p>
                </Authorizing>
            </AuthorizeRouteView>
            <FocusOnNavigate RouteData="routeData" Selector="h1" />
        </Found>
    </Router>
</CascadingAuthenticationState>
```

Y en la pantalla que hay que proteger, la etiqueta de ruta:

```razor
@page "/productos/alta"
@attribute [Authorize]

<h1>Alta de producto</h1>
```

```mermaid
graph TD
    A["Alguien teclea<br/>/productos/alta"] --> B{"AuthorizeRouteView<br/>¿está identificado?"}
    B -->|"Sí, y con permiso"| C["La pantalla se pinta"]
    B -->|"Sí, pero sin permiso"| D["NotAuthorized:<br/>aviso dentro de la app"]
    B -->|"No"| E["Al login con la vuelta anotada<br/>returnUrl"]

    style A fill:#607D8B,color:#fff
    style B fill:#9C27B0,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
```

📌 **Ejemplo real:** Cualquier panel interno: pones la dirección a mano en la barra y acabas en el formulario de acceso con tu vuelta pendiente; si ya estabas dentro pero no tienes el rol, la app te dice que no con cara de casa, sin sacarte fuera.

> ⚠️ **Advertencia:** la protección de ruta es de interfaz: decide si se pinta. Los datos siguen siendo del servidor: una API sin sus propias comprobaciones sigue siendo una API abierta, con pantalla o sin ella. Lo viste en la unidad anterior y aquí no cambia nada.

> 📝 **Nota:** el `RedirectToLogin` es una pieza de Identity que redirige a la dirección de acceso con la `returnUrl` de vuelta; las plantillas con `-au Individual` la traen montada. Si la pintas a tu manera, no olvides anotar a dónde volver tras entrar.

## 16.4. Tokens para el cliente que vive sin sesión en el servidor

Hasta aquí, la sesión viaja en cookie y el servidor la reconoce (el modelo de la unidad anterior). El problema es del cliente que baja el programa: si su API vive en otro origen o no hay servidor propio detrás, la cookie no le sirve, y entonces el camino es el token.

| | Sesión por cookie | Token (Bearer) |
|---|---|---|
| **Quién la mantiene** | El navegador, automáticamente | Tu código, en cada petición |
| **Dónde viaja** | Cabecera automática del origen | `Authorization: Bearer ...` que tú añades |
| **Conviene cuando** | Misma aplicación, mismo origen | Cliente con API separada o entrada por tercero |
| **Dónde se guarda** | El navegador, protegida | Memoria o almacenamiento, con su riesgo |

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Tu cliente (WASM)
    participant A as Tu API

    U->>C: Entra con usuario y contraseña
    C->>A: POST de acceso
    A-->>C: 200 + token firmado
    Note over C: Se guarda (memoria o almacén)
    C->>A: Peticiones con Authorization: Bearer
    A-->>C: Datos si el token es válido
    Note over A: El token se valida y caduca:<br/>si no, 401 y vuelta a entrar
```

📌 **Ejemplo real:** Cualquier aplicación con API propia y sin servidor de sesión: al entrar, el servidor entrega un token, la interfaz lo guarda y desde entonces cada petición lo lleva. Si caduca, el cliente vuelve a pedir acceso: es el mismo contrato del banco, en otra cartera.

> ⚠️ **Advertencia:** un token guardado es una llave guardada: en el almacenamiento del navegador lo puede leer cualquier script, así que la XSS deja de ser un detalle y pasa a ser un robo de identidad. Tokens cortos, renovación y, cuando la seguridad pesa, cookie con las mismas cabeceras de siempre.

> 💡 **Consejo:** para tu cliente de clase, con su servidor propio, la cookie de siempre sigue siendo el camino corto; el token entra cuando la API se separa o cuando la entrada es con cuenta externa (punto 13.7), que es cuando Identity entrega credenciales en lugar de sesiones.

## 16.5. Buenas prácticas

- **El estado baja, la decisión es del servidor**: `AuthorizeView` adorna; el candado real es de rutas y de API
- **Sin condiciones escritas a mano**: `AuthorizeView`, `Roles` y `Policy` en lugar de `if` sobre claims
- **Ruta protegida con `AuthorizeRouteView`**: quien teclea la dirección pasa por el control
- **Cookie para mismo origen, token para cliente separado**: y sabiendo dónde se guarda cada cosa
- **401 es un estado de la interfaz**: el cliente debe saber traducirlo en "vuelve a entrar", no en pantalla muda
- **Protege también los datos**: tu API valida igual que tu interfaz, aunque la interfaz diga que no

## 16.6. Reto: identifica a quien entra en tu cliente de Funkos

> Pon Identity delante de tu cliente: quien entra saluda, quien no, entra; y el panel de administración solo se pinta para quien tiene el rol.

### 16.6.1. Contexto

**Paso 0:** en papel, dibuja quién ve qué: visitante, cliente registrado y administrador, con las pantallas en filas. El Identity lo monta la plantilla con `-au Individual` y lo que ya montaste en la unidad anterior sirve aquí tal cual.

### 16.6.2. Mapa de accesos

| Pantalla | Visitante | Cliente | Administrador |
|---|---|---|---|
| Listado y ficha | Se ve | Se ve | Se ve |
| Cabecera | "Entrar" | Su nombre y "Salir" | Su nombre y "Salir" |
| Alta y edición | Al login | Aviso de sin permiso | Se ve |
| Panel de administración | Al login | Aviso de sin permiso | Se ve |

### 16.6.3. Retos

1. **En papel primero:** termina el mapa de accesos de la tabla; eso va al README
2. Crea o rehaz la aplicación con `-au Individual` (o monta Identity sobre la existente) y comprueba que registro y acceso funcionan con sus redirecciones
3. Envuelve el enrutador con `CascadingAuthenticationState` y pon `AuthorizeRouteView` con su `NotAuthorized`; comprueba que tecleando `/productos/alta` sin entrar acabas en el formulario de acceso con la vuelta anotada
4. Protege la pantalla de alta con `@attribute [Authorize]` y comprueba que, aun entrado sin rol, el `NotAuthorized` muestra tu aviso de dentro de la aplicación
5. Monta la cabecera con `AuthorizeView`: comprueba que sin entrar enseña "Entrar" y que después de entrar enseña el nombre y "Salir"
6. Crea dos roles (cliente y administrador) y un usuario administrador; añade el botón de "Alta" con `AuthorizeView Roles="Administrador"` y comprueba que solo aparece para ese usuario
7. Comprueba que el mapa de accesos se cumple entero, fila a fila, y que la consola del navegador está sin errores

**Puntos extra:**

- Si tu cliente consume una API separada, monta el camino de token del 16.4 y comprueba que una petición sin él devuelve **401** que tu interfaz traduce en "vuelve a entrar"
- Añade una política en el servidor (por ejemplo, "solo con correo verificado") y usa `Policy="..."` en el `AuthorizeView` en lugar del rol

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Estado que baja** | Identity resuelve quién eres; `CascadingAuthenticationState` lo reparte por el árbol |
| **`AuthorizeView`** | Pinta distinto por usuario, rol o política, sin `if` escritos a mano |
| **Rutas protegidas** | `AuthorizeRouteView` + `@attribute [Authorize]`: quien teclea la dirección, pasa por ahí |
| **Adorno y candado** | La interfaz decide qué se pinta; el servidor y la ruta, qué se puede hacer |
| **Cookie o token** | Mismo origen, cookie automática; cliente separado, token en cada petición |
| **Comprobado** | Mapa de accesos cumplido fila a fila; redirección al login con vuelta; aviso de sin permiso dentro de la app; "Entrar"/nombre en la cabecera; "Alta" solo con rol; **200** y consola limpia |

**¿Qué viene después?**

En el siguiente punto toca el otro lado de la moneda de la calidad: cómo se prueban estas piezas sin abrir el navegador y qué hacer cuando algo del renderizado se porta mal.
