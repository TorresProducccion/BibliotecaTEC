# BibliotecaTEC

Aplicación de escritorio en Java para administrar una biblioteca con Oracle Database. En pantalla aparece con el nombre "Libro Tech". Es un proyecto académico hecho en equipo.

## Funcionalidades

- Inicio de sesión con dos roles: administrador y usuario regular.
- Libros: registro, edición y consulta.
- Préstamos y devoluciones.
- Usuarios de la biblioteca.
- Multas.
- Reportes.
- Administración de empleados, solo para el rol administrador.

La base de datos tiene parte de la lógica: triggers para la disponibilidad de libros y las sanciones, vistas, funciones, procedimientos y paquetes PL/SQL.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Lenguaje | Java 8 |
| Interfaz | Swing, FlatLaf 2.4, JCalendar 1.4 |
| Datos | Oracle Database, JDBC (ojdbc8 19.3.0.0), PL/SQL |
| Compilación | Maven, proyecto de NetBeans |

## Estructura

```
iLib-main/
├── pom.xml
├── ProyectoBiblioteca_VersionbuenaV3.sql    Script más reciente de la base de datos
├── ProyectoBiblioteca_VersionbuenaV2.sql    Versión anterior
├── Diccionario/ y Diccionario Nuevo/        Diccionario de datos en HTML
├── lib/                                     Dependencia local (AbsoluteLayout)
└── src/main/java/com/mycompany/
    ├── db/                                  Conexión a Oracle
    ├── interfaces/                          Interfaces de acceso a datos
    ├── ilib/                                Implementaciones DAO y ventanas principales
    ├── models/                              Clases del dominio
    ├── utils/                               Utilidades
    └── views/                               Pantallas
```

## Requisitos

- JDK 8 o superior
- Maven o NetBeans
- Oracle Database en `localhost:1521` con SID `orcl`

## Base de datos

1. Cree un usuario de Oracle para la aplicación. El código usa `C##admin`.
2. Ejecute `iLib-main/ProyectoBiblioteca_VersionbuenaV3.sql` con ese usuario. Revíselo antes: incluye consultas de prueba y datos de ejemplo.
3. Agregue en la tabla `USERLOGIN` una cuenta con `USER_ROLE` igual a `Admin` o `Regular`.

## Configuración

La conexión está escrita en el código, en `db/Database.java`, `views/UserLogin.java` y `views/RegisterEmple.java`. Los valores son de un entorno local de desarrollo. Cámbielos por los de su base y no use esa contraseña en otro lugar.

## Ejecución

Abra `iLib-main` en NetBeans y ejecute el proyecto. La clase principal es `com.mycompany.views.UserLogin`.

También se puede con Maven, desde `iLib-main`:

```
mvn compile exec:java -Dexec.mainClass=com.mycompany.views.UserLogin
```

## Estado y limitaciones

- No tiene pruebas automatizadas.
- Las contraseñas de los usuarios se comparan en texto plano, así que no es apto para producción.
- El repositorio conserva la carpeta `target`, con archivos compilados del proyecto original.
- Esta documentación se hizo revisando el código. La aplicación no se ejecutó al prepararla.

## Equipo

Commits en la rama principal:

- DeSotoCR: 44
- Alexander Torres Hernández (alexkun90): 24. Trabajó en las pantallas y en el acceso a datos.
- Fabián Zúñiga: 10
- Levistong Roosemberg: 6

El historial completo se conserva con los autores originales.
