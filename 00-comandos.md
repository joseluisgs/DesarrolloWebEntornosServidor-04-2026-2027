- [00. Guía de supervivencia: comandos .NET CLI](#00-guía-de-supervivencia-comandos-net-cli)
  - [1. Crear proyectos y soluciones](#1-crear-proyectos-y-soluciones)
  - [2. Compilar y ejecutar](#2-compilar-y-ejecutar)
  - [3. Paquetes NuGet](#3-paquetes-nuget)
  - [4. .NET tools: herramientas globales](#4-net-tools-herramientas-globales)
  - [5. Paquetes del cliente: LibMan y npm](#5-paquetes-del-cliente-libman-y-npm)
  - [6. Tests](#6-tests)
  - [7. Formateo de código](#7-formateo-de-código)
  - [8. Docker](#8-docker)
  - [9. Git](#9-git)



# 00. Guía de supervivencia: comandos .NET CLI

> 💡 **Punto de partida:** Esta guía recopila todos los comandos de `dotnet` que necesitas para crear, compilar, ejecutar, testear y desplegar las aplicaciones Blazor de esta unidad. Guárdala como referencia rápida; el día del examen, esta página te saca de más de un aprieto.

En este punto aprenderás a crear proyectos y bibliotecas de componentes por consola, compilarlos y publicarlos, gestionar sus paquetes y herramientas, correr los tests desde la terminal y encerrarlo todo en Docker.

**Objetivos de aprendizaje:**

- Crear proyectos, bibliotecas de componentes y soluciones con la CLI de .NET 11
- Gestionar paquetes NuGet y herramientas globales, incluida LibMan
- Compilar, ejecutar, observar en vivo y publicar con los comandos esenciales
- Ejecutar tests y formatear el código desde la terminal
- Construir imágenes y levantar la aplicación con Docker

📌 **Ejemplo real:** AulaChat. Cuando hay que arrancar el cliente web de la clase, el comando es `dotnet watch --project AulaChatNet.Client.Web`; la biblioteca de componentes que comparten la web y el escritorio es una `razorclasslib` más de la solución.

## 1. Crear proyectos y soluciones

Las plantillas de .NET 11 crean los proyectos de la unidad de un golpe. Empieza siempre por mirar qué hay instalado.

### Plantillas disponibles

```bash
# Ver todas las plantillas instaladas
dotnet new list

# Filtrar por familia Blazor
dotnet new list blazor

# Buscar una plantilla concreta
dotnet new list razorclasslib
dotnet new list nunit
```

### Crear proyecto

```bash
# Aplicación web Blazor (el modelo unificado de .NET 11)
dotnet new blazor -n TiendaClient -f net11.0

# El modo de interactividad que usa la plantilla por defecto
dotnet new blazor -n TiendaClient -int Server       # se ejecuta en el servidor
dotnet new blazor -n TiendaClient -int WebAssembly  # se ejecuta en el navegador
dotnet new blazor -n TiendaClient -int Auto         # servidor mientras baja el cliente
dotnet new blazor -n TiendaClient -int None         # solo representación estática

# Sin páginas de ejemplo, para empezar de cero
dotnet new blazor -n TiendaClient --empty

# Con Identity montada (registro, login y logout)
dotnet new blazor -n TiendaClient -au Individual

# Aplicación independiente que solo corre en el navegador
dotnet new blazorwasm -n TiendaClientWasm

# Instalable y capaz de arrancar sin conexión
dotnet new blazorwasm -n TiendaClientWasm --pwa

# Biblioteca de componentes compartida por varios huéspedes
dotnet new razorclasslib -n TiendaClient.Components

# Un componente Razor suelto
dotnet new razorcomponent -n TarjetaProducto

# Biblioteca de clases para la lógica sin interfaz
dotnet new classlib -n TiendaClient.Shared

# Proyecto de tests NUnit
dotnet new nunit -n TiendaClient.Test
```

> 📝 **Nota:** Desde .NET 10 ya no existe plantilla de Blazor Server ni de Blazor WebAssembly alojado: la plantilla `blazor` es la única vía recomendada y el modo se elige con `-int`.

### Crear solución

```bash
# Crear solución (desde .NET 10 se genera un .slnx, XML legible)
dotnet new sln -n TiendaClient

# Añadir proyectos a la solución
dotnet sln TiendaClient.slnx add TiendaClient/TiendaClient.csproj
dotnet sln TiendaClient.slnx add TiendaClient.Components/TiendaClient.Components.csproj
dotnet sln TiendaClient.slnx add TiendaClient.Test/TiendaClient.Test.csproj

# Listar los proyectos de la solución
dotnet sln TiendaClient.slnx list

# Quitar un proyecto de la solución
dotnet sln TiendaClient.slnx remove TiendaClient.Test/TiendaClient.Test.csproj

# Migrar una solución antigua .sln al formato .slnx
dotnet sln migrate
```

> 💡 **Consejo:** `-int` fija el modo por defecto de la plantilla; más adelante verás que el modo se puede elegir página a página, así que esa primera elección no ata al proyecto.

## 2. Compilar y ejecutar

Estos comandos compilan el proyecto para verificar errores, lo ejecutan en el servidor de desarrollo con recarga en vivo y lo publican para producción.

```bash
# Compilar (el primer gran comprobador de errores)
dotnet build

# Compilar en Release
dotnet build --configuration Release

# Ejecutar un proyecto concreto (imprescindible con varios proyectos)
dotnet run --project TiendaClient

# Ejecutar en un puerto concreto
dotnet run --project TiendaClient --urls "http://localhost:5031"

# Desarrollo con recarga en vivo: guardas y la app se actualiza
dotnet watch --project TiendaClient

# Publicar para producción
dotnet publish -c Release -o ./publish

# Publicar autocontenido (sin instalar .NET en el servidor)
dotnet publish -c Release --self-contained -r linux-x64 -o ./publish

# Limpiar las carpetas de compilación (bin/ y obj/)
dotnet clean

# Restaurar los paquetes NuGet
dotnet restore
```

> 💡 **Consejo:** en cuanto la solución tenga más de un proyecto, `dotnet run` necesita `--project`; si no, te preguntará cuál quieres arrancar. Y antes de un `git commit`, borra `bin/` y `obj/` con `dotnet clean`.

**Runtime async (.NET 11):** en los proyectos asincrónicos se activa por proyecto en el `.csproj`. No hace falta `EnablePreviewFeatures` en `net11.0`:

```xml
<PropertyGroup>
  <Features>$(Features);runtime-async=on</Features>
</PropertyGroup>
```

📌 **Ejemplo real:** Al publicar el modo cliente, la carpeta `publish` sale con HTML, CSS, JavaScript y las DLL listas: no hace falta instalar .NET en el servidor, cualquier servidor de ficheros los sirve.

## 3. Paquetes NuGet

Los paquetes NuGet son librerías externas que añades a tu proyecto. Se gestionan con comandos de CLI o desde el IDE.

```bash
# Añadir un paquete
dotnet add package bunit

# Añadir una versión concreta
dotnet add package NUnit --version 4.3.2

# Eliminar un paquete
dotnet remove package bunit

# Listar los paquetes del proyecto
dotnet list package

# Paquetes con vulnerabilidades conocidas
dotnet list package --vulnerable

# Paquetes desactualizados
dotnet list package --outdated
```

### Paquetes habituales de esta unidad

```bash
# Cliente SignalR para el modo WebAssembly (punto 08)
dotnet add package Microsoft.AspNetCore.SignalR.Client

# Capa reactiva de la store central (punto 12)
dotnet add package System.Reactive

# Tests de componentes con bUnit (punto 17)
dotnet add package bunit
dotnet add package NUnit
dotnet add package NUnit3TestAdapter
dotnet add package NUnit.Analyzers
dotnet add package FluentAssertions
dotnet add package Moq
dotnet add package Microsoft.NET.Test.Sdk
dotnet add package coverlet.collector
```

## 4. .NET tools: herramientas globales

Las herramientas globales de .NET son utilidades CLI que se instalan una vez y se usan desde cualquier proyecto. LibMan, que usas en el apartado siguiente, es una de ellas.

```bash
# Listar las herramientas instaladas globalmente
dotnet tool list -g

# Instalar LibMan (solo una vez por equipo)
dotnet tool install -g Microsoft.Web.LibraryManager.Cli

# Actualizar una herramienta
dotnet tool update -g Microsoft.Web.LibraryManager.Cli

# Desinstalar una herramienta
dotnet tool uninstall -g Microsoft.Web.LibraryManager.Cli

# Herramientas locales del proyecto (se comparten por Git)
dotnet new tool-manifest
dotnet tool install --local Microsoft.Web.LibraryManager.Cli
dotnet tool list
```

## 5. Paquetes del cliente: LibMan y npm

Blazor no se libra del CSS y del JavaScript del navegador: alguien tiene que bajar las librerías que usan tus componentes. Hay dos caminos, y no compiten entre sí.

### LibMan: pocas librerías sueltas

LibMan descarga solo los ficheros que le pides, sin árbol de dependencias. Los proveedores disponibles son `cdnjs`, `jsdelivr`, `unpkg` y `filesystem`.

```bash
# Crear el manifiesto libman.json en la raíz del proyecto
libman init

# Añadir una librería y descargarla al sitio que le digas
libman install jquery@3.2.1 --provider cdnjs --destination wwwroot/scripts/jquery --files jquery.min.js

# Recrear los ficheros a partir del manifiesto (tras clonar el repositorio)
libman restore

# Borrar los ficheros descargados (el manifiesto se queda)
libman clean

# Actualizar o quitar una librería
libman update jquery --to 3.3.1
libman uninstall jquery
```

### npm: cuando hace falta un build

Si el proyecto necesita compilar Sass, empaquetar JavaScript o usar scripts, npm es el camino.

```bash
# Empezar un package.json
npm init -y

# Instalar una librería y anotarla en package.json
npm install bootstrap

# Instalar solo para desarrollo (generadores, analizadores)
npm install --save-dev sass

# Ejecutar los scripts definidos en package.json
npm run build

# Comprobar vulnerabilidades conocidas
npm audit
```

> 💡 **Consejo:** con dos o tres librerías sueltas, LibMan; en cuanto haya un `npm run build` de por medio, npm. Mezclar los dos en el mismo proyecto solo añade confusión.

## 6. Tests

Los tests verifican que tu código funciona correctamente. Se ejecutan con los mismos comandos de siempre, sin abrir el navegador.

```bash
# Ejecutar todos los tests
dotnet test

# Con verbosidad
dotnet test --verbosity normal

# Un test concreto por nombre
dotnet test --filter "FullyQualifiedName~NombreDelTest"

# Los tests de un proyecto concreto
dotnet test TiendaClient.Test/TiendaClient.Test.csproj

# Cobertura de código
dotnet test --collect:"XPlat Code Coverage"
```

> 📝 **Nota:** bUnit monta el componente en memoria, dispara sus eventos y te deja leer lo que pintó: no hace falta navegador para comprobar que un botón cambia el contador.

## 7. Formateo de código

El formateo automático asegura que todo el equipo usa el mismo estilo de código. Se ejecuta con `dotnet format`.

```bash
# Formatear según el .editorconfig del proyecto
dotnet format

# Solo estilo de código
dotnet format style

# Comprobar sin modificar (útil en integración continua)
dotnet format --verify-no-changes
```

## 8. Docker

La imagen depende del modo: el modo servidor lleva el entorno de ejecución de .NET dentro; el modo cliente solo sirve ficheros estáticos.

```bash
# Publicar la versión de producción
dotnet publish -c Release -o ./publish

# Construir la imagen
docker build -t tienda-client .

# Levantarla
docker run -p 8080:8080 --rm tienda-client

# Ver qué está corriendo y sus logs
docker ps
docker logs <id-del-contenedor>

# Con docker-compose
docker compose up -d --build
docker compose logs -f
docker compose down
```

> 💡 **Consejo:** antes de tocar Docker, comprueba que `dotnet publish` funciona en local: el contenedor repite exactamente esos mismos pasos y un error de compilación se ve igual dentro que fuera.

## 9. Git

Estos comandos de Git son los que usarás a diario para controlar versiones de tu código.

```bash
# Estado del repositorio
git status
git status --short

# Añadir cambios
git add -A                  # Todo
git add 00-comandos.md      # Un archivo concreto

# Commitear (los mensajes van en español)
git commit -m "feat: descripción del cambio"
git commit -m "fix: corrección"
git commit -m "docs: documentación"

# Subir y bajar
git push
git pull

# Historial
git log --oneline -10

# Diferencias
git diff
git diff --staged

# Ramas
git checkout -b feature/nueva-funcionalidad
git checkout main
git branch -d feature/nueva-funcionalidad
```

> 📝 **Nota:** Esta guía se irá ampliando con los comandos nuevos que aparezcan a medida que avancemos por la unidad.
