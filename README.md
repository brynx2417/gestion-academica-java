# Sistema Académico con Patrones de Diseño (Java)

Aplicación de escritorio académica desarrollada en **Java** con **Maven** y **MySQL**, orientada a la gestión de usuarios, alumnos, docentes, cursos, horarios, matrículas, calificaciones y pensiones aplicando patrones de diseño.

## Tecnologías utilizadas
* **Lenguaje / Build:** Java, Maven (`pom.xml`)
* **Interfaz:** Java Swing (`src/main/java/org/mackas/ui/`)
* **Base de datos:** MySQL (scripts y procedimientos almacenados en `database/`)

## Patrones de diseño implementados
* **Singleton:** conexión a base de datos (`ConexionMySQL.java`)
* **Builder:** construcción de entidades (`AlumnoBuilder.java`, `DocenteBuilder.java`)
* **Factory:** creación de servicios (`ServiceFactory.java`)
* **Strategy:** procesamiento de pagos (`PagoBBVA.java`, `PagoBCP.java`, `PagoVisa.java`)
* **State:** estados de pensión (`PensionPendiente.java`, `PensionPagada.java`)
* **Proxy:** control de acceso a calificaciones (`CalificacionProxy.java`)
* **Repository / DAO:** separación entre acceso a datos y lógica de negocio

## Estructura principal
* `src/main/java/org/mackas/` : código fuente (`model`, `repository`, `service`, `ui`, `util`)
* `database/` : scripts SQL (`01_crear_base_y_tablas.sql`, `02_procedimientos.sql`, `03_datos_prueba.sql`)
* `pom.xml` : dependencias y configuración Maven

## Ejecución local
1. Ejecuta los scripts de `database/` en MySQL en orden: `01` → `02` → `03`.
2. Ajusta la conexión local en `src/main/java/org/mackas/util/singlenton/ConexionMySQL.java`.
3. Abre el proyecto en tu IDE (NetBeans o IntelliJ) y ejecuta `Main.java` o `Login.java`.

## Nota
Proyecto académico en entorno local; no incluye credenciales de producción.
