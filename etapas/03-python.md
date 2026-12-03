# Etapa 3: Programación con Python

[← Etapa 2](02-redes.md) · [Índice](../README.md) · [Siguiente: Hacking práctico →](04-hacking-practico.md)

## Por qué

No hace falta ser programador para empezar en seguridad, pero programar te permite automatizar tareas, leer y adaptar herramientas y entender cómo funcionan los ataques. Python es el lenguaje más usado para esto.

## Recorrido mínimo gratuito

- **Lectura y ejercicios:** [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/), de Harvard, hasta la clase de archivos (*File I/O*).
- **Práctica:** el contador de accesos de esta página.
- **Resultado comprobable:** tu programa da exactamente el resultado esperado.

## Qué aprender

- [ ] Crear un archivo `.py` y ejecutarlo.
- [ ] Variables, tipos de datos y operadores.
- [ ] Condiciones (`if`) y bucles (`for`, `while`).
- [ ] Funciones.
- [ ] Listas, diccionarios y cadenas de texto.
- [ ] Leer y escribir archivos.
- [ ] Gestionar errores con `try` y `except`.
- [ ] Importar módulos, crear un entorno virtual e instalar paquetes con `pip`.
- [ ] Peticiones web con `requests` y conexiones con `socket`.

## Lectura

- [**CS50's Introduction to Programming with Python**](https://cs50.harvard.edu/python/): curso gratuito de Harvard pensado para quien nunca ha programado. Cada clase tiene vídeo, [apuntes escritos](https://cs50.harvard.edu/python/notes/0/) y ejercicios que se corrigen solos. En inglés.
- [**Tutorial oficial de Python**](https://docs.python.org/es/3/tutorial/) **(ES)**: gratuito y traducido. Da por hecho que ya has programado algo, así que úsalo como consulta después de las primeras clases de CS50. Los capítulos 3 a 8 cubren lo que necesitas.
- [**Automate the Boring Stuff with Python**](https://automatetheboringstuff.com): libro gratuito para leer en la web, en inglés. Muy práctico para aprender a automatizar.

## Práctica

### 1. Tu primer programa

En Kali, escribe `nano hola.py`, añade la línea `print("Hola")`, guarda con Ctrl+O, confirma el nombre con Intro y sal con Ctrl+X. Ejecútalo con `python3 hola.py`.

### 2. Contador de accesos

Guarda estas líneas en un archivo llamado `accesos.log`. Son un registro ficticio de un servidor web:

```text
192.168.56.10 - - [03/Dec/2026:10:00:01] "GET / HTTP/1.1" 200
192.168.56.11 - - [03/Dec/2026:10:00:02] "GET /login HTTP/1.1" 200
192.168.56.10 - - [03/Dec/2026:10:00:05] "POST /login HTTP/1.1" 401
192.168.56.12 - - [03/Dec/2026:10:00:09] "GET / HTTP/1.1" 200
192.168.56.10 - - [03/Dec/2026:10:00:12] "POST /login HTTP/1.1" 401
```

Escribe un programa que lea el archivo y cuente las peticiones de cada IP. El resultado debe ser:

```text
192.168.56.10: 3
192.168.56.11: 1
192.168.56.12: 1
```

**Ampliación:** muestra qué IP tiene inicios de sesión fallidos (código `401`) y cuántos. Debe salir `192.168.56.10` con 2. Varios fallos de inicio de sesión desde una misma IP son un indicio que merece investigarse: así se empiezan a detectar los intentos de adivinar contraseñas.

### 3. Revisor de cabeceras

Crea un entorno virtual e instala `requests`:

```bash
python3 -m venv venv
source venv/bin/activate
pip install requests
```

Si al crear el entorno aparece un error sobre `ensurepip`, instala lo que falta con `sudo apt install python3-venv` y repite la primera orden.

Escribe un programa que muestre el código de respuesta y las cabeceras de `http://IP_DE_METASPLOITABLE/`.

### 4. Escáner de puertos

Con el módulo `socket`, escribe un programa que pruebe los puertos 1 a 1024 de Metasploitable y muestre los abiertos. Compara su resultado con `nmap -p 1-1024 IP_DE_METASPLOITABLE`, que prueba exactamente los mismos puertos. **Solo contra tu laboratorio.**

También te sirven los retos de la categoría *General Skills* de [picoCTF](https://picoctf.org).

## Has terminado cuando…

**Imprescindible**

- [ ] Tu contador de accesos da el resultado esperado.
- [ ] Explicas cada línea de tu código y sabes modificarlo (por ejemplo, para contar rutas en vez de IPs).
- [ ] Lees un script corto de otra persona y explicas qué hace.

**Para ir más allá**

- [ ] Tu escáner encuentra los mismos puertos abiertos que `nmap -p 1-1024`.
- [ ] Has terminado el curso CS50P.

---

[← Etapa 2](02-redes.md) · [Índice](../README.md) · [Siguiente: Hacking práctico →](04-hacking-practico.md)
