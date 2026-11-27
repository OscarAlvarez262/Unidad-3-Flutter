<img width="953" height="272" alt="image" src="https://github.com/user-attachments/assets/a2f6ab2e-8b99-47a5-9a7d-1fe4695e6b87" />

#  Prácticas Flutter - Unidad 3

Este repositorio reúne las prácticas y ejercicios realizados durante la tercera unidad de la materia **Desarrollo de Aplicaciones para Dispositivos Móviles**, utilizando **Flutter, Dart y SQLite**.

## Temáticas principales trabajadas

A lo largo de las prácticas se trabajaron diferentes elementos para desarrollar aplicaciones móviles interactivas con validación de datos y persistencia local:

- Uso de Flutter y Dart.
- Navegación entre pantallas mediante menú lateral desplegable (`Drawer`) y `DrawerHeader`.
- Navegación entre vistas mediante barra inferior (`BottomNavigationBar`).
- Diseño de interfaces estructuradas con `Scaffold`, `AppBar`, `Card` y `ListTile`.
- Creación y control de formularios mediante `Form`, `GlobalKey<FormState>` y `TextFormField`.
- Captura y limpieza de datos mediante `TextEditingController`.
- Validación de formatos de entrada mediante expresiones regulares (`RegExp`).
- Manejo de visibilidad de contraseñas (`obscureText` e `IconButton`).
- Notificaciones visuales al usuario mediante `SnackBar` y ventanas emergentes (`AlertDialog`).
- Creación de listas dinámicas con separadores mediante `ListView.separated`.
- Persistencia de datos local con **SQLite** (`sqflite` y soporte multiplataforma de escritorio con `sqflite_common_ffi`).
- Implementación del patrón **Singleton** para la gestión de la base de datos (`Databasehelper`).
- Operaciones **CRUD** completas (Crear, Leer, Actualizar y Eliminar registros).
- Diseño de bases de datos relacionales (llaves primarias, llaves foráneas `FOREIGN KEY` con `ON DELETE CASCADE`).
- Ejecución de operaciones atómicas mediante transacciones (`transaction`) y consultas relacionales con `INNER JOIN`.

## Prácticas realizadas

Durante la unidad se desarrollaron diferentes ejercicios para poner en práctica los conceptos anteriores:

- **Práctica 1 (Navigator Drawer y Validaciones):** Implementación de un menú lateral desplegable (`Drawer`) para alternar entre tres pantallas (`Pagina1`, `Pagina2` y `Pagina3`), cada una con formularios validados mediante expresiones regulares (`RegExp`) para teléfonos mexicanos (`+52`), correos electrónicos y precios con formato de moneda.
- **Práctica 2 (CRUD de Usuarios con SQLite y Drawer):** Desarrollo de un sistema de gestión de usuarios con base de datos local **SQLite**, permitiendo registrar usuarios en la vista `Agregar` (validando correo, usuario en mayúsculas y contraseña) y consultar, editar mediante `AlertDialog` o eliminar registros en la vista `Mostrardatos`.
- **Práctica 3 (Agenda Relacional con SQLite y BottomNavigationBar):** Implementación de una agenda móvil con navegación inferior y base de datos relacional de dos tablas vinculadas (`usuarios` y `datos`), integrando registro de cinco campos validados, consulta combinada mediante `INNER JOIN`, vista de detalles al tocar cada tarjeta y actualización/eliminación segura mediante transacciones.

## Manual del programador

El repositorio también incluye un **Manual del programador**, donde se documenta el código comentado línea por línea y el funcionamiento detallado de las aplicaciones realizadas durante la unidad.

## Requisitos

Para ejecutar las prácticas se necesita:

- Flutter SDK.
- Dart.
- Paquetes `sqflite`, `sqflite_common_ffi` y `path`.
- Android Studio o un entorno compatible (Windows, macOS, Linux o emulador Android).
- Un dispositivo físico o emulador.
- Un editor de código como Visual Studio Code o Android Studio.
