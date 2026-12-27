# 🐚 Minishell — Unix Shell Implementation

<p align="center">
  <strong>Implementación de una shell inspirada en Bash, desarrollada desde cero en C.</strong>
  <br>
  Proyecto del cursus de 42 Fundación Telefónica.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue?style=flat-square&logo=c" />
  <img src="https://img.shields.io/badge/Platform-Linux-orange?style=flat-square&logo=linux" />
  <img src="https://img.shields.io/badge/Build-Makefile-lightgrey?style=flat-square&logo=gnu" />
  <img src="https://img.shields.io/badge/School-42-black?style=flat-square" />
</p>

---

## 📖 Descripción

**Minishell** es un intérprete de comandos desarrollado en C que reproduce las funcionalidades fundamentales de una shell Unix, tomando Bash como referencia.

El proyecto consiste en comprender e implementar desde cero el funcionamiento interno de una terminal: desde la interpretación de las instrucciones introducidas por el usuario hasta la creación y gestión de procesos, la comunicación entre ellos y el control de los recursos del sistema.

A través de este desarrollo se trabajan conceptos fundamentales de programación de bajo nivel, arquitectura de sistemas Unix y gestión de procesos.

## 🚀 Funcionalidades

Minishell incorpora las siguientes características:

| Funcionalidad | Descripción |
|---|---|
| **Ejecución de comandos** | Ejecución de programas mediante rutas absolutas, relativas o búsqueda en el `PATH`. |
| **Pipes (`\|`)** | Comunicación entre procesos, conectando la salida de un comando con la entrada del siguiente. |
| **Redirecciones** | Entrada (`<`), salida (`>`), append (`>>`) y heredoc (`<<`). |
| **Built-ins** | Implementación de `echo`, `cd`, `pwd`, `export`, `unset`, `env` y `exit`. |
| **Historial** | Navegación por comandos anteriores mediante las teclas de dirección. |
| **Señales** | Gestión de `SIGINT` y `SIGQUIT`, reproduciendo el comportamiento de Bash. |
| **Variables de entorno** | Gestión y expansión de variables de entorno. |
| **Parsing** | Análisis de comandos, tokenización y tratamiento de comillas y caracteres especiales. |

## 🛠️ Tecnologías

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,linux,bash,git,github" />
</p>

- **C:** lenguaje principal de desarrollo.
- **Linux / Unix:** entorno de desarrollo y ejecución.
- **Bash:** referencia para la implementación y comportamiento de la shell.
- **Makefile:** automatización del proceso de compilación.
- **Git / GitHub:** control de versiones y colaboración.

### Conceptos aplicados

Durante el desarrollo se han trabajado diferentes conceptos de programación de sistemas:

- Creación y gestión de procesos mediante `fork()`, `execve()` y `wait()`.
- Comunicación entre procesos mediante pipes.
- Gestión de descriptores de archivos.
- Redirecciones y manipulación de la entrada y salida estándar.
- Tratamiento de señales del sistema.
- Gestión dinámica de memoria y prevención de fugas.
- Tokenización, análisis sintáctico e interpretación de comandos.

## ⚙️ Instalación y ejecución

### Requisitos

- Sistema operativo Linux o entorno compatible.
- Compilador GCC o compatible.
- Make.
- Biblioteca Readline.

### 1. Clonar el repositorio

```bash
git clone [URL_DEL_REPOSITORIO]
cd minishell
```

### 2. Compilar

```bash
make
```

### 3. Ejecutar

```bash
./minishell
```

Una vez iniciado, aparecerá el indicador de comandos:

```bash
Prompt:
```

Desde este momento podrás introducir comandos y utilizar las funcionalidades implementadas.

### 4. Limpieza

Para eliminar los archivos objeto:

```bash
make clean
```

Para eliminar también el ejecutable:

```bash
make fclean
```

Para salir de Minishell, utiliza el comando `exit` o pulsa `Ctrl + D`.

## ⚠️ Limitaciones

Aunque Minishell implementa gran parte de las funcionalidades esenciales de Bash, existen algunas características que quedan fuera del alcance del proyecto:

- Expansión de comodines (`*`).
- Variables temporales.

## 👥 Colaboradores

Proyecto desarrollado en equipo como parte del cursus de **42 Fundación Telefónica**.

- [arivas-q](https://github.com/arivas-q)
- [mruiz-ur](https://github.com/mruiz-ur)

El desarrollo ha implicado colaboración, distribución de tareas, integración de módulos, depuración y resolución conjunta de problemas.

## 📚 Recursos

- Manuales del sistema mediante `man`.
- Documentación de Linux y Unix.
- Documentación de Bash.
- Comunidad de estudiantes de 42 Málaga.

También se utilizaron herramientas de inteligencia artificial como apoyo para consultar el funcionamiento de determinados comandos, comprender conceptos y mejorar la organización del código, manteniendo los requisitos de la Norminette como referencia.

---

<p align="center">
  <strong>🐚 Minishell</strong>
  <br>
  <i>Entendiendo qué ocurre detrás de cada comando, proceso a proceso.</i>
</p>
