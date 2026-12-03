# Etapa 1: Linux y la terminal

[← Etapa 0](00-antes-de-empezar.md) · [Índice](../README.md) · [Siguiente: Redes →](02-redes.md)

## Por qué

La mayoría de servidores de internet funcionan con Linux, y casi todas las herramientas de seguridad se usan desde la terminal. Sin soltura aquí, todo lo demás se hace cuesta arriba.

## Qué aprender

- [ ] Cómo se organiza el sistema de archivos (`/`, `/home`, `/etc`, `/var`, `/tmp`).
- [ ] Moverte y ver archivos: `pwd`, `ls`, `cd`, `cat`, `less`, `head`, `tail`.
- [ ] Manejar archivos: `cp`, `mv`, `rm`, `mkdir`, `touch`.
- [ ] Usuarios y permisos: `whoami`, `sudo`, `chmod`, `chown` y qué significa `rwx`.
- [ ] Buscar: `find`, `grep`, `which`.
- [ ] Tuberías y redirecciones: `|`, `>`, `>>`, `<`.
- [ ] Procesos: `ps`, `top`, `kill`.
- [ ] Instalar programas con `apt` y gestionar servicios con `systemctl`.
- [ ] Editar archivos desde la terminal con `nano`.
- [ ] Conectarte a otra máquina con `ssh`.
- [ ] Escribir scripts de Bash sencillos, con variables, `if` y bucles `for`.

## Lectura

- [**The Linux Command Line**](https://linuxcommand.org/tlcl.php), de William Shotts. Libro gratuito y legal, en inglés. Es el mejor punto de partida: lee las partes 1 y 2 y la introducción a los scripts.
- [**Linux Journey**](https://linuxjourney.com): lecciones cortas y ordenadas, en inglés.
- [**explainshell**](https://explainshell.com): pega cualquier comando y te explica cada parte. Muy útil cuando copias algo de internet.

## Práctica

- [**OverTheWire: Bandit**](https://overthewire.org/wargames/bandit/): un juego por niveles que se juega desde la terminal. Cada nivel te enseña un comando nuevo. Es la mejor práctica gratuita para esta etapa.
- **TryHackMe:** busca las salas *Linux Fundamentals* en [tryhackme.com](https://tryhackme.com).
- Usa tu Kali a diario: crea carpetas, busca archivos y escribe un script que haga algo útil para ti.

## Opcional (de pago)

- *Linux Basics for Hackers*, de OccupyTheWeb. Enfocado a la seguridad, en inglés.

## Has terminado cuando…

- [ ] Te mueves por el sistema sin usar el ratón.
- [ ] Explicas qué hace `chmod 750 archivo` sin buscarlo.
- [ ] Encuentras todos los archivos `.conf` de `/etc` que contienen una palabra concreta.
- [ ] Escribes un script de Bash que recorre los archivos de una carpeta y hace algo con cada uno.
- [ ] Has superado al menos el nivel 15 de Bandit.
