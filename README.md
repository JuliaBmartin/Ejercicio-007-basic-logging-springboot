# Block3-Logging (Spring Boot)

Este proyecto es un ejercicio práctico para comprender cómo configurar y personalizar el sistema de registro (logging) en una aplicación Spring Boot mediante el uso de un archivo de configuración de Logback (`logback-spring.xml`).

---

## 📝 Descripción

El ejercicio demuestra cómo separar los mensajes de log según su nivel de severidad y cómo enviarlos a diferentes destinos (consola y archivos persistentes) con políticas de rotación.

### Componentes y Configuración Principal:

1. **`Main.java`**:
   - Implementa `CommandLineRunner` para ejecutarse automáticamente al iniciar la aplicación.
   - Emite dos mensajes de prueba utilizando un `Logger` de SLF4J:
     - `logger.warn("Mensaje WARN");`
     - `logger.error("Mensaje ERROR");`

2. **`logback-spring.xml`**:
   - Configura el comportamiento de Logback en el arranque de Spring Boot.
   - **`CONSOLE`**: Appender para la consola del sistema. Filtra de manera estricta utilizando `LevelFilter` para mostrar **únicamente** mensajes de nivel `WARN`. Cualquier otro nivel es rechazado (`onMismatch="DENY"`).
   - **`FILE_ALL`**: Appender de archivo rotativo (`RollingFileAppender`) que almacena registros en `logs/spring-logging.log`.
     - Utiliza un `LevelFilter` para guardar **únicamente** mensajes de nivel `ERROR`.
     - Cuenta con una política de tamaño máximo por archivo de `5KB` (`SizeBasedTriggeringPolicy`).
     - Al superar el límite de tamaño, realiza una rotación en una ventana de 1 a 5 archivos (`spring-logging-1.log`, `spring-logging-2.log`, etc.).
   - **`<root level="INFO">`**: Nivel de log raíz establecido en `INFO`. Evita que niveles inferiores (como `DEBUG` o `TRACE`) pasen al motor de procesamiento general.

---

## 🚀 Cómo Ejecutar y Probar

Puedes compilar y ejecutar el proyecto desde tu IDE favorito o utilizando la línea de comandos de Maven:

```bash
mvn spring-boot:run
```

### Comprobación de Resultados:

1. **En la Consola**:
   - Observarás que se imprime la línea correspondiente al log de nivel `WARN`:
     ```text
     2026-06-24 09:09:55 [main] WARN  com.example.block3_logging.Main - Mensaje WARN
     ```
   - El mensaje `ERROR` **no** se mostrará en la consola debido al filtro estricto de nivel `WARN`.

2. **En los Ficheros de Logs**:
   - Se creará un directorio llamado `logs` en la raíz del proyecto.
   - En el archivo `logs/spring-logging.log` verás registrado el mensaje `ERROR`:
     ```text
     2026-06-24 09:09:55 [main] ERROR com.example.block3_logging.Main - Mensaje ERROR
     ```
   - El mensaje `WARN` **no** se guardará en este archivo debido al filtro estricto de nivel `ERROR`.

---

## 💡 Conceptos Clave Aprendidos

* **`LevelFilter`**: Filtra eventos basándose en la coincidencia exacta de nivel (por ejemplo, solo `WARN` o solo `ERROR`), a diferencia de `ThresholdFilter` que permite el nivel especificado y superiores.
* **`RollingFileAppender`**: Permite guardar logs en ficheros de texto y gestionar el espacio en disco de manera automática mediante rotaciones basadas en políticas de tamaño o fecha.
* **`Root Level`**: Umbral general de logs. Si está en `INFO`, los logs de nivel `DEBUG` o `TRACE` son omitidos directamente antes de llegar a los filtros de los appenders.

---

# Block3-Logging (Spring Boot) - English

This project is a practical exercise to understand how to configure and customize the logging system in a Spring Boot application using a Logback configuration file (`logback-spring.xml`).

---

## 📝 Description

The exercise demonstrates how to separate log messages based on their severity level and direct them to different outputs (console and persistent files) with rotation policies.

### Main Components and Configuration:

1. **`Main.java`**:
   - Implements `CommandLineRunner` to run automatically when the application starts.
   - Emits two test messages using an SLF4J `Logger`:
     - `logger.warn("Mensaje WARN");`
     - `logger.error("Mensaje ERROR");`

2. **`logback-spring.xml`**:
   - Configures Logback behavior at Spring Boot startup.
   - **`CONSOLE`**: Console appender. Uses `LevelFilter` to display **only** `WARN` level messages. Any other levels are denied (`onMismatch="DENY"`).
   - **`FILE_ALL`**: A rolling file appender (`RollingFileAppender`) that writes logs to `logs/spring-logging.log`.
     - Uses `LevelFilter` to store **only** `ERROR` level messages.
     - Has a size-based triggering policy of `5KB` (`SizeBasedTriggeringPolicy`).
     - When the file size limit is reached, it rotates files using a fixed-window policy of 1 to 5 files (`spring-logging-1.log`, `spring-logging-2.log`, etc.).
   - **`<root level="INFO">`**: Root log level set to `INFO`. This prevents lower levels (like `DEBUG` or `TRACE`) from entering the processing engine.

---

## 🚀 How to Run and Test

You can build and run the project from your favorite IDE or via the Maven command line:

```bash
mvn spring-boot:run
```

### Checking the Output:

1. **In the Console**:
   - You will see the line corresponding to the `WARN` level log printed:
     ```text
     2026-06-24 09:09:55 [main] WARN  com.example.block3_logging.Main - Message WARN
     ```
   - The `ERROR` message **will not** be displayed on the console due to the strict `WARN` level filter.

2. **In the Log Files**:
   - A directory named `logs` will be created in the project root.
   - In `logs/spring-logging.log`, you will find the `ERROR` level message recorded:
     ```text
     2026-06-24 09:09:55 [main] ERROR com.example.block3_logging.Main - Message ERROR
     ```
   - The `WARN` message **will not** be saved in this file due to the strict `ERROR` level filter.

---

## 💡 Key Concepts Learned

* **`LevelFilter`**: Filters logging events based on exact level matching (e.g., only `WARN` or only `ERROR`), unlike `ThresholdFilter` which allows the specified level and higher.
* **`RollingFileAppender`**: Saves logs to files and automatically manages disk space through size-based or time-based rollover policies.
* **`Root Level`**: General logging threshold. If set to `INFO`, logs of level `DEBUG` or `TRACE` are discarded immediately before reaching any appender filters.
