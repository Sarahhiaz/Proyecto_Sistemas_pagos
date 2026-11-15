# Sistema de Procesamiento de Pagos 💳 💵 🧾 💻

Sistema de Procesamiento de Pagos es una aplicación desarrollada para facilitar el registro de ventas y el procesamiento de diferentes formas de pago dentro de un mismo sistema. La aplicación permite realizar pagos en efectivo, tarjeta, transferencia bancaria y medios electrónicos, aplicando validaciones específicas para cada método antes de completar una transacción.

El sistema también permite llevar un control de las transacciones realizadas, identificar pagos aprobados o rechazados y generar un resumen general de las operaciones. Para su desarrollo se aplicaron diferentes conceptos de Programación Orientada a Objetos, como clases, objetos, interfaces, herencia, polimorfismo, encapsulamiento y manejo de excepciones.

## Para comenzar ▶️

Para ejecutar correctamente el proyecto es necesario descargar o clonar el repositorio y abrirlo utilizando Apache NetBeans.

El sistema cuenta con los siguientes módulos principales:

* Registro de ventas 🧾
* Procesamiento de pagos 💳
* Pago en efectivo 💵
* Pago con tarjeta 💳
* Transferencia bancaria 🏦
* Pago electrónico 💻
* Consulta de transacciones 🔎
* Resumen de pagos 📊
* Validación de datos ingresados ✅

## Requisitos 👀

```text
Java JDK 21
Apache NetBeans 22
Sistema operativo compatible con Java
Git para control de versiones
GitHub para almacenamiento del repositorio
MongoDB para la persistencia de información
```

## Instrucciones de instalación y ejecución

## Requisitos del sistema 👀

Antes de ejecutar el proyecto se recomienda tener instaladas las siguientes herramientas:

```text
Java JDK 21
Apache NetBeans 22
MongoDB Community Server (MongoDB Compass es opcional)
Git
```

### Java JDK 21

El proyecto fue desarrollado utilizando **Java JDK 21**.

Puede comprobar la versión instalada ejecutando:

```text
java -version
```

Debe aparecer una versión correspondiente a Java 21.

También puede comprobar el compilador con:

```text
javac -version
```

---

## Apache NetBeans 22 ☕

El proyecto puede abrirse desde **Apache NetBeans 22**.

Descarga oficial:

[Downloading Apache NetBeans 22](https://netbeans.apache.org/front/main/download/nb22/)

Es importante verificar que NetBeans esté utilizando JDK 21.

En NetBeans puede comprobarlo desde:

```text
Tools → Java Platforms
```

Debe aparecer Java 21 dentro de las plataformas disponibles.

---

## MongoDB 🍃

Para el almacenamiento de información se utiliza MongoDB.

Puede utilizar:

```text
MongoDB Community Server
```

y opcionalmente:

```text
MongoDB Compass
```

MongoDB Compass facilita la visualización de las bases de datos, colecciones y registros almacenados.

Descarga:

[Download MongoDB Community Server | MongoDB](https://www.mongodb.com/try/download/community)

---

# Instalación del proyecto 🚀

## Opción 1. Descargar el proyecto

Descargar el archivo `.zip` del repositorio y descomprimirlo en una ubicación conocida.

Ejemplo:

```text
C:\Proyectos\Sistemas_procesamientos_pagos
```

---

## Opción 2. Clonar mediante Git

Si se tiene Git instalado, se puede utilizar:

```text
https://github.com/Sarahhiaz/Proyecto_Sistemas_pagos.git
```

Después ingresar a la carpeta `Sistemas_procesamientos_pagos`.

---

# Abrir el proyecto en NetBeans 📂

1. Abrir Apache NetBeans 22.
2. Seleccionar:

```text
File → Open Project
```

3. Buscar la carpeta `Sistemas_procesamientos_pagos`.
4. Seleccionarla y presionar `Open Project`.
5. Esperar que NetBeans cargue las clases, formularios y dependencias.

---

# Configuración de MongoDB 🗄️

Antes de ejecutar el sistema, MongoDB debe encontrarse iniciado.

La configuración local recomendada es:

```text
Servidor: localhost
Puerto: 27017
```

La cadena de conexión local normalmente tendrá una estructura similar a:

```text
mongodb://localhost:27017
```

La base de datos debe utilizar el nombre definido dentro del proyecto.

> No deben incluirse credenciales reales en el repositorio ni en los archivos entregados.

## Plantilla de configuración

Si el proyecto incluye un archivo de configuración para MongoDB, debe utilizarse únicamente como plantilla.

Ejemplo:

```text
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=sistema_pagos
```

Si MongoDB utiliza autenticación, deben colocarse las credenciales de prueba correspondientes en el entorno local y no subir contraseñas reales al repositorio.

Ejemplo de referencia:

```text
MONGODB_URI=mongodb://USUARIO:CONTRASENA@localhost:27017
```

No almacenar información financiera ni credenciales reales.

---

# Preparar la base de datos 🗃️

Dentro de la carpeta de entrega correspondiente a MongoDB se deben incluir los archivos necesarios para inicializar o restaurar los datos.

Antes de ejecutar la aplicación se debe:

1. Iniciar MongoDB.
2. Crear o restaurar la base de datos.
3. Crear las colecciones requeridas.
4. Importar los registros de prueba.
5. Verificar que exista el usuario de prueba requerido para el Login.

---

# Dependencias 📦

El proyecto necesita las librerías correspondientes para trabajar con MongoDB.

Si las dependencias aparecen correctamente dentro de `Libraries`, no es necesario realizar ninguna configuración adicional.

Si NetBeans muestra errores como:

```text
package com.mongodb.client does not exist
```

o:

```text
cannot find symbol MongoClient
```

significa que el MongoDB Java Driver no está disponible en el proyecto.

En ese caso se deben agregar las dependencias correspondientes al proyecto antes de compilar.

Los drivers se encuentran en la carpeta de drivers de mongoDB.zip, junto a sus indicaciones para su descarga.

---

# Compilar el proyecto 🔨

Después de abrir el proyecto en NetBeans:

1. Clic derecho sobre el proyecto.
2. Seleccionar:

```text
Clean and Build
```

3. Esperar a que aparezca:

```text
BUILD SUCCESSFUL
```

Si aparecen errores, revisar primero:

- JDK configurado.
- Dependencias.
- Conexión con MongoDB.
- Imports.
- Nombre de paquetes.
- Clase principal.

---

# Ejecutar el proyecto ▶️

Una vez compilado correctamente:

1. Clic derecho sobre el proyecto.
2. Seleccionar `Run`.

También puede utilizarse el botón `▶ Run Project`.

NetBeans ejecutará la clase principal configurada.

La clase inicial del proyecto se encuentra dentro del paquete `principal` y debe corresponder a `Main.java`.

## Configurar la clase principal

Si NetBeans pregunta qué clase ejecutar, seleccionar `principal.Main`.

También puede configurarse desde:

```text
Project → Properties → Run → Main Class
```

Seleccionar `principal.Main` y guardar los cambios.

---

# Solución de problemas 🛠️

## El proyecto no ejecuta

Verificar que Java JDK 21 esté instalado, que NetBeans esté configurado con JDK 21, que la clase principal esté configurada y que las dependencias estén disponibles.

## Error `cannot find symbol`

Realizar `Clean and Build`. Si continúa, verificar imports, paquetes y dependencias.

## Error relacionado con MongoDB

Si aparece `MongoTimeoutException` o un error de conexión similar, verificar:

1. Que MongoDB esté iniciado.
2. Que el puerto sea correcto.
3. Que la URI sea correcta.
4. Que la base de datos exista.
5. Que las credenciales de prueba sean correctas si se utiliza autenticación.

## MongoDB no conecta en localhost

Verificar que el servicio esté iniciado. En Windows se puede revisar desde `Servicios → MongoDB`. También se puede abrir MongoDB Compass e intentar conectarse mediante `mongodb://localhost:27017`.

## NetBeans utiliza otra versión de Java

Ir a `Tools → Java Platforms` y agregar JDK 21 si no aparece. Después, revisar `Project → Properties → Libraries → Java Platform` y seleccionar JDK 21.

## La aplicación inicia desde una clase incorrecta

Configurar `Project → Properties → Run → Main Class` y seleccionar `principal.Main`.
## Funcionalidades principales ⚙️

* Registrar ventas utilizando un código único.
* Validar que los campos obligatorios no se encuentren vacíos.
* Verificar que el importe de una venta sea numérico y mayor que cero.
* Seleccionar únicamente los métodos de pago disponibles en el sistema.
* Procesar pagos mediante efectivo, tarjeta, transferencia bancaria o pago electrónico.
* Validar los datos específicos correspondientes a cada método de pago.
* Verificar que el importe del pago corresponda al importe pendiente de la venta.
* Evitar el procesamiento de ventas inexistentes.
* Evitar que una venta que ya fue pagada pueda procesarse nuevamente.
* Verificar que el dinero recibido en efectivo sea suficiente para cubrir el importe de la venta.
* Registrar pagos aprobados y rechazados.
* Evitar que un pago rechazado cambie una venta al estado de pagada.
* Consultar las transacciones realizadas.
* Generar un resumen de los pagos registrados.

## Validaciones implementadas ✅

El sistema realiza diferentes comprobaciones antes de procesar una venta o un pago con el propósito de mantener la consistencia de la información.

Entre las principales validaciones se encuentran:

* El código de la venta debe ser único.
* La descripción y los campos obligatorios no pueden estar vacíos.
* No se aceptan campos que contengan únicamente espacios en blanco.
* El importe debe ser numérico y mayor que cero.
* El método de pago debe ser una de las opciones permitidas.
* Los datos específicos de cada método deben cumplir con el formato establecido.
* El número de tarjeta debe cumplir con el formato definido para las pruebas.
* El correo electrónico debe contener un formato válido.
* Los datos de transferencia bancaria deben estar completos.
* El importe del pago debe coincidir con el importe de la venta.
* El efectivo recibido debe ser suficiente para realizar el pago.
* Una venta pagada no puede volver a procesarse.
* Un pago rechazado no cambia el estado de la venta a pagada.
* Los datos utilizados durante las pruebas deben ser ficticios y no contener información financiera real.

## Desarrolladores 👥

* **Chavarria Diaz, Cristian Sarahi** - [Sarahhiaz 🐙](https://github.com/Sarahhiaz)
* **Lopez Hernandez, Cristian Alexander** - [Lh21012-ux 🐙](https://github.com/Lh21012-ux)

## Herramientas utilizadas 🔨

* [Apache NetBeans](https://netbeans.apache.org/) - Entorno de desarrollo utilizado para programar y organizar el proyecto en Java.
* [Java JDK 21](https://www.oracle.com/java/) - Plataforma utilizada para el desarrollo y ejecución de la aplicación.
* [Java Swing](https://docs.oracle.com/javase/tutorial/uiswing/) - Biblioteca utilizada para desarrollar las interfaces gráficas del sistema.
* [MongoDB](https://www.mongodb.com/) - Base de datos utilizada para almacenar la información del proyecto.
* [Git](https://git-scm.com/) - Herramienta utilizada para llevar el control de versiones del código fuente.
* [GitHub](https://github.com/) - Plataforma utilizada para almacenar el repositorio y registrar las contribuciones realizadas por los integrantes.
* [StarUML](https://staruml.io/) - Herramienta utilizada para apoyar el diseño de diagramas UML.
* [draw.io](https://app.diagrams.net/) - Herramienta utilizada para elaborar diagramas y representar gráficamente el funcionamiento del sistema.



## Enlaces de interés 🔎

* Repositorio de GitHub: agregar enlace del repositorio del proyecto.
* Documento técnico: agregar enlace cuando el documento se encuentre disponible.
* Manual de usuario: agregar enlace cuando el manual se encuentre disponible.
* Video de demostración: agregar enlace cuando el video se encuentre disponible.

## Licencia :closed_lock_with_key 🔐:
<a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/"><img alt="Licencia Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc/4.0/88x31.png" /></a><br />Esta obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">Licencia Creative Commons Atribución-NoComercial 4.0 Internacional</a>.

Mira el archivo [LICENSE]() para mas detalles :scroll:

---

**Sistema de Procesamiento de Pagos - Proyecto de Programación Orientada a Objetos 💳**
