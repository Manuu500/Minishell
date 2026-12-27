
# 🐚 Minishell — Desarrollo de una Shell Unix

**Implementación desde cero de una shell inspirada en Bash, desarrollada en C como parte del programa formativo de 42 Fundación Telefónica.**

Minishell es un intérprete de comandos diseñado para reproducir las funcionalidades fundamentales de una terminal Bash en sistemas Linux. El proyecto profundiza en el funcionamiento interno de una shell, abordando desde el análisis y procesamiento de comandos hasta la gestión de procesos, descriptores de archivos y señales del sistema.

Desarrollado íntegramente en **C**, este proyecto permite poner en práctica conceptos fundamentales de programación de bajo nivel y administración de sistemas Unix.

## 🚀 Funcionalidades principales

Minishell implementa las siguientes funcionalidades:

- **Ejecución de comandos:** ejecución de programas del sistema mediante rutas absolutas, relativas o búsqueda en las variables de entorno.
- **Tuberías (Pipes):** conexión de varios comandos, permitiendo transmitir la salida de un proceso como entrada de otro.
- **Redirecciones:** gestión de entrada (`<`), salida (`>`), escritura en modo añadido (`>>`) y heredoc (`<<`).
- **Comandos internos (Built-ins):** implementación de comandos esenciales como `echo`, `cd`, `pwd`, `export`, `unset`, `env` y `exit`.
- **Historial de comandos:** navegación por los comandos ejecutados anteriormente mediante las teclas de dirección.
- **Gestión de señales:** tratamiento de señales como `SIGINT` y `SIGQUIT` para reproducir el comportamiento de una terminal.
- **Variables de entorno:** gestión y expansión de variables de entorno.
- **Análisis de comandos:** procesamiento de la entrada del usuario, separación de instrucciones y tratamiento de comillas y caracteres especiales.

## 🛠️ Tecnologías y conocimientos aplicados

| Tecnología | Aplicación |
|---|---|
| **C** | Lenguaje principal de desarrollo |
| **Linux / Unix** | Entorno de ejecución |
| **Bash** | Referencia para el comportamiento de la shell |
| **Makefile** | Automatización de la compilación |
| **Git / GitHub** | Control de versiones y trabajo colaborativo |

### Conceptos de programación trabajados

- Creación y gestión de procesos (`fork`, `execve`, `wait`).
- Comunicación entre procesos mediante pipes.
- Gestión de descriptores de archivos y redirecciones.
- Tratamiento y gestión de señales.
- Asignación y liberación dinámica de memoria.
- Análisis sintáctico, tokenización e interpretación de comandos.

## ⚙️ Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone [URL_DEL_REPOSITORIO]
cd minishell
```

### 2. Compilar el proyecto

```bash
make
```

### 3. Ejecutar Minishell

```bash
./minishell
```

Al iniciarse, aparecerá el siguiente indicador de comandos:

```bash
Prompt:
```

Desde ese momento podrás ejecutar comandos como lo harías en una terminal convencional.

### 4. Limpiar los archivos generados

```bash
make clean
make fclean
```

Para salir del programa, utiliza el comando `exit` o pulsa `Ctrl + D`.

## ⚠️ Limitaciones conocidas

Aunque Minishell reproduce numerosas funcionalidades esenciales de Bash, algunas características quedan fuera del alcance de esta implementación:

- Expansión de comodines (`*`).
- Variables temporales.

## 👥 Colaboradores

Proyecto desarrollado en equipo como parte del programa formativo de **42 Fundación Telefónica**.

- **arivas-q**
- **mruiz-ur**

El desarrollo implicó trabajo colaborativo, resolución conjunta de problemas, integración de código, depuración y organización de diferentes módulos del programa.

## 📚 Recursos y agradecimientos

- Comunidad de estudiantes de 42 Málaga.
- Manuales oficiales de Linux disponibles mediante `man`.
- Documentación técnica y referencias del sistema.

Se utilizaron herramientas de inteligencia artificial como apoyo para consultar el funcionamiento de determinados comandos, comprender algunos conceptos y mejorar la organización del código, manteniendo como referencia los requisitos de la Norminette.

---

**Minishell — Comprendiendo qué ocurre detrás de la terminal, proceso a proceso.** 🐚
