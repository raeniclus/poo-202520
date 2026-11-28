# FerrePro - Sistema de Gestión para Ferretería

Aplicación de escritorio desarrollada en Java con interfaz gráfica Swing para la administración integral de la ferretería FerrePro. El proyecto corresponde al trabajo final del curso de Programación Orientada a Objetos (POO) de la Universidad Continental y permite gestionar inventarios, clientes, usuarios y reportes de ventas conectados a una base de datos local.

## Funcionalidades Principales

* **Autenticación y Control de Acceso:** Inicio de sesión con validación de credenciales para el ingreso al sistema.
* **Gestión de Usuarios:** Registro, consulta y administración de los perfiles con acceso a la aplicación.
* **Gestión de Clientes:** Registro de nuevos clientes y mantenimiento de la base de datos de compradores.
* **Control de Productos:** Administración del catálogo e inventario de artículos de la ferretería.
* **Reporte de Ventas:** Consulta y generación de reportes de transacciones filtrados por fechas.

## Tecnologías y Librerías Utilizadas

* **Lenguaje:** Java (JDK)
* **Entorno de Desarrollo:** Apache NetBeans
* **Base de Datos:** Microsoft Access (`AccesEF.accdb`)
* **Conectividad a Datos:** UCanAccess 3.0.7, Jackcess 2.1.3, HSQLDB 2.3.1
* **Interfaz Gráfica:** Java Swing con tema visual FlatLaf 3.6 y componentes JCalendar / DateChooser

## Estructura del Proyecto

* `src/examenfinal/`: Contiene el código fuente (`.java`), los diseños de formularios (`.form`), la clase de conexión (`cConnection.java`) y los recursos gráficos.
* `lib/`: Incluye todas las librerías `.jar` externas necesarias para la interfaz y la conexión con Access.
* `AccesEF.accdb`: Archivo de base de datos relacional del sistema.

## Requisitos e Instalación

1. Tener instalado **Java Development Kit (JDK)** y **Apache NetBeans**.
2. Clonar o descargar este repositorio en su equipo local:
   ```bash
   git clone https://github.com/raeniclus/poo-202520.git
   ```
3. Abrir Apache NetBeans, seleccionar **File > Open Project** y elegir la carpeta descargada.
4. Verificar en **Project Properties > Libraries** que los archivos `.jar` ubicados en la carpeta `lib/` estén correctamente vinculados.
5. Verificar la ruta del archivo `AccesEF.accdb` dentro de la clase `cConnection.java` en caso de que la conexión requiera actualizar la ubicación local.
6. Ejecutar el proyecto desde el formulario principal (`frmIniciarSesion.java`).

## Autor

* **Sebastián Cuya** — Ingeniería de Sistemas e Informática, Universidad Continental
