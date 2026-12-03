# Etapa 3: Programación con Python

[← Etapa 2](02-redes.md) · [Índice](../README.md) · [Siguiente: Hacking práctico →](04-hacking-practico.md)

## Por qué

No hace falta ser programador para empezar en seguridad, pero saber programar te permite automatizar tareas, leer y adaptar herramientas y entender cómo funcionan los ataques. Python es el lenguaje más usado para esto.

## Qué aprender

- [ ] Variables, tipos de datos y operadores.
- [ ] Condiciones (`if`) y bucles (`for`, `while`).
- [ ] Funciones.
- [ ] Listas, diccionarios y cadenas de texto.
- [ ] Leer y escribir archivos.
- [ ] Importar módulos e instalar paquetes con `pip`.
- [ ] Gestionar errores con `try` y `except`.
- [ ] Peticiones web con `requests` y conexiones con `socket`.
- [ ] Recibir argumentos desde la terminal con `argparse`.

## Lectura

- [**Tutorial oficial de Python**](https://docs.python.org/es/3/tutorial/) **(ES)**: gratuito y traducido. Lee hasta el capítulo de módulos.
- [**Automate the Boring Stuff with Python**](https://automatetheboringstuff.com): libro gratuito para leer en la web, en inglés. Muy práctico para aprender a automatizar.

## Curso con ejercicios

- [**CS50's Introduction to Programming with Python**](https://cs50.harvard.edu/python/), de Harvard: gratuito, con vídeos y ejercicios que se corrigen solos. Si quieres una base más amplia de informática, está [CS50x](https://cs50.harvard.edu/x/).

## Práctica

Haz estos miniproyectos **solo contra tu laboratorio**:

1. **Escáner de puertos** con `socket` que pruebe los puertos de 1 a 1024 de Metasploitable 2.
2. **Lector de registros:** un script que lea un log de accesos y cuente las peticiones de cada IP.
3. **Revisor de cabeceras:** un script que muestre las cabeceras HTTP de una web de tu laboratorio.

También te sirven los retos de la categoría *General Skills* de [picoCTF](https://picoctf.org).

## Has terminado cuando…

- [ ] Escribes un script de 50-100 líneas sin copiar de ningún sitio.
- [ ] Tu escáner de puertos funciona contra tu laboratorio.
- [ ] Lees un script de Python de otra persona y explicas qué hace.
