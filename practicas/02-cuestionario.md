# Cuestionario de investigación y desarrollo (I+D): aplicaciones web híbridas y componentes de servidor en .NET

**Instrucciones:** Responde cada pregunta de forma clara y concisa. Puedes usar ejemplos de código si es necesario.

## PARTE 1 (puntos 00-10)

1.  **Plantillas y CLI:** Compara la plantilla `blazor` con la `blazorwasm` y explica cuándo elegirías `-int Auto` en la primera; argumenta qué ganas y qué pierdes con `--empty` y con `-au Individual`.

2.  **Arquitectura de componentes:** Tu tienda tiene un catálogo público y un panel interno de gestión. Decide qué casa (servidor, cliente o híbrido) conviene a cada uno y justifica la elección con los tres criterios del punto: quién paga la carga, dónde vive la lógica y qué viaja por la red.

3.  **Modelo unificado:** Diseña una misma aplicación con una pantalla de solo lectura y otra interactiva. Explica qué hace el prerender en cada una y por qué tu código de arranque puede ejecutarse dos veces.

4.  **Anatomía de un componente:** Un componente carga una lista de productos. Describe su recorrido completo por el ciclo de vida (`OnInitialized`, `OnParametersSet`, `OnAfterRender`, `Dispose`) y explica por qué cargar datos en `OnAfterRender` es un error.

5.  **Componentes reutilizables:** Diseña el contrato de una tarjeta de producto: qué propiedades recibe, qué aviso sube y qué hueco deja para contenido externo. Argumenta por qué el padre no debe modificar el objeto que le pasa.

6.  **Enlazado y eventos:** Tu tienda tiene un buscador que filtra mientras se escribe y un botón "Buscar" clásico. Explica qué eventos y qué enlaces usarías en cada caso, y por qué quitas elementos de la lista filtrada por referencia y no por índice.

7.  **Enrutamiento y navegación:** Dibuja el mapa de rutas de tu tienda (portada, listado, ficha con identificador, búsqueda con query y alta protegida), explica qué ve alguien que teclea una dirección inexistente y cómo marcarías el enlace activo del menú.

8.  **Servidor y circuitos:** Compara una petición HTTP con un circuito de Blazor servidor: qué vive cuánto, qué pasa con F5 y con una desconexión larga, y en qué dos casos NO elegirías este modo.

9.  **WebAssembly:** Describe la primera y la segunda visita a tu cliente: qué baja, qué se queda en caché y qué cambia con la huella. Después explica qué puede hacer la aplicación sin conexión con su PWA y qué le sigue faltando.

10. **Convivencia:** Tienes una aplicación Razor Pages de hace dos años y quieres meterle componentes. Enumera la preparación mínima del proyecto (las cuatro piezas), el modo de render que usarías y por dónde empiezas la migración si no quieres reescribirlo todo.

11. **Formularios y validación:** Un atacante envía un precio negativo con F12 y JavaScript desactivado. Explica qué lo detiene en cada capa, por qué la respuesta del servidor ante una regla incumplida es **422** y qué dos límites protegen la subida de una imagen.

## PARTE 2 (puntos 11-20)

12. **Interoperabilidad:** Diseña el botón "Copiar enlace" de una ficha: qué dirección tiene cada llamada, si usas función global o módulo ES y por qué, dónde creas y dónde liberas la referencia, y qué pasa si lo intentas durante el prerender.

13. **Estado multinivel y store:** Tres piezas sin parentesco necesitan el mismo contador. Compara la cascada con la store central para este caso, escribe las tres reglas de la store y decide qué va al almacén del navegador y qué a base de datos, y por qué.

14. **Servicios de terceros:** Tu pantalla junta avatar, mapa y clima de un tercero. Explica dónde viven las claves, qué haces si el tercero no contesta, qué pasa si no manda cabeceras CORS, cómo traduces un **429** y qué ves del flujo de inicio de sesión con cuenta externa.

15. **Híbrido y huéspedes:** Reparte el código de tu cliente entre biblioteca compartida y huéspedes, y explica el patrón de interfaz que permite que la misma store funcione con `localStorage` en el navegador y con un fichero en el escritorio.

16. **Escritorio con BlazorWebView:** Enumera los pasos críticos del proyecto WPF (SDK, TFM, paquete, registro, proveedor y ventana) y di qué le ocurre a la ventana con cada error típico: SDK plano, TFM sin versión de Windows y falta de `AddWpfBlazorWebView`.

17. **Autenticación y autorización:** Un compañero dice "con ocultar el botón ya está protegido". Desmonta su argumento describiendo el recorrido completo: `CascadingAuthenticationState`, `AuthorizeView`, `AuthorizeRouteView` con `@attribute [Authorize]`, y en qué caso usarías cookie y en cuál token.

18. **Pruebas y depuración:** Señala qué probarías de una tarjeta de producto y qué dejarías fuera, cómo montarías un servicio falso, qué papel juega el `ErrorBoundary` en tus pruebas y por qué orden depurarías un fallo en servidor, navegador y escritorio.

19. **Rendimiento:** Tu listado con 5.000 figuras va lento. Diseña el plan de medición antes de tocar nada, y explica las palancas en orden: virtualización, pintadas redundantes, carga diferida de ensamblados, poda y AOT, con el coste de cada una.

20. **Documentación y despliegue:** Prepara la entrega de tu cliente: qué documentas de cada componente y dónde vive el catálogo, qué compruebas de accesibilidad, y qué carpeta sale de `dotnet publish` en cada uno de los tres modos.

21. **Resumen y transferencia:** Explica con tus palabras cómo decides entre servicio inyectado, estado en cascada y store central, y señala tres cosas de esta unidad que te llevarás a la UD05 aunque cambies de lenguaje.

---

**Instrucciones para el alumnado:**

Estas preguntas requieren **investigación, análisis y justificación técnica**. Se espera que:

1. **Investigues** en la documentación oficial de .NET y Blazor, en los puntos de la unidad y en recursos técnicos.
2. **Comparen** diferentes enfoques (por ejemplo, modo servidor frente a modo cliente, cascada frente a store, cookie frente a token).
3. **Justifiques** tus respuestas con argumentos técnicos sólidos y con ejemplos de tu propio cliente.
4. **Relaciones** los conceptos con principios de diseño (separación de capacidades, seguridad por defecto, medición antes de optimizar).

**Formato de respuesta esperado:**

- Respuestas de **desarrollo** (no solo definiciones).
- Incluir **ventajas/desventajas**, **casos de uso** y **ejemplos concretos**.
- Mencionar **compromisos** (trade-offs) cuando sea aplicable.
- Citar fuentes cuando sea necesario.
