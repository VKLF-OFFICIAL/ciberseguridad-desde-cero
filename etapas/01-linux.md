# Etapa 1: Linux y la terminal

[← Etapa 0](00-antes-de-empezar.md) · [Índice](../README.md) · [Siguiente: Redes →](02-redes.md)

## Por qué

La mayoría de servidores de internet funcionan con Linux, y casi todas las herramientas de seguridad se usan desde la terminal. Sin soltura aquí, todo lo demás cuesta el doble.

## Recorrido mínimo gratuito

- **Lectura:** partes 1 y 2 de [*The Linux Command Line*](https://linuxcommand.org/tlcl.php).
- **Práctica:** [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/).
- **Resultado comprobable:** superas el nivel 10 de Bandit.

## Qué aprender

- [ ] Cómo se organiza el sistema de archivos (`/`, `/home`, `/etc`, `/var`, `/tmp`).
- [ ] Moverte y ver archivos: `pwd`, `ls`, `cd`, `cat`, `less`, `head`, `tail`.
- [ ] Manejar archivos: `cp`, `mv`, `rm`, `mkdir`, `touch`.
- [ ] Usuarios y permisos: `whoami`, `sudo`, `chmod`, `chown` y qué significa `rwx`.
- [ ] Buscar: `find`, `grep`, `which`.
- [ ] Encadenar órdenes y guardar resultados: `|`, `>`, `>>`, `<`.
- [ ] Procesos: `ps`, `top`, `kill`.
- [ ] Instalar programas con `apt` y gestionar servicios con `systemctl`.
- [ ] Editar archivos desde la terminal con `nano`.
- [ ] Conectarte a otra máquina con `ssh`.
- [ ] Escribir scripts de Bash sencillos, con variables, `if` y bucles `for`.

## Lectura

- [**The Linux Command Line**](https://linuxcommand.org/tlcl.php), de William Shotts. Libro gratuito y legal, en inglés. Lee las partes 1 y 2, y después la introducción a los scripts.
- [**Linux Journey**](https://linuxjourney.com): lecciones cortas y ordenadas, en inglés. Útil para repasar.
- [**explainshell**](https://explainshell.com): pega cualquier orden y te explica cada parte. Úsalo siempre que copies algo de internet.

## Práctica

- [**OverTheWire: Bandit**](https://overthewire.org/wargames/bandit/): un juego por niveles que se juega desde la terminal. Cada nivel te obliga a aprender una orden nueva. Las instrucciones de cada nivel están en su web.
- **TryHackMe** (*gratuito en parte*): busca las salas *Linux Fundamentals* en [tryhackme.com](https://tryhackme.com). Comprueba que la sala sea gratuita antes de empezar.
- **Tu Kali, a diario:** organiza tus apuntes en carpetas, busca archivos y escribe un script que te ahorre algo de trabajo.

## Errores que verás mucho

| En inglés | Significa |
|---|---|
| `Permission denied` | Permiso denegado: tu usuario no puede hacer eso. Revisa los permisos o si necesitas `sudo`. |
| `No such file or directory` | No existe el archivo o la carpeta. Revisa la ruta y las mayúsculas. |
| `command not found` | Orden no encontrada: está mal escrita o el programa no está instalado. |

## Para ir más allá (de pago, opcional)

- *Linux Basics for Hackers*, de OccupyTheWeb. Linux orientado a la seguridad, en inglés.

## Has terminado cuando…

**Imprescindible**

- [ ] Te mueves por el sistema y manejas archivos sin usar el ratón.
- [ ] Explicas qué hace `chmod 750 archivo` sin buscarlo.
- [ ] Has superado el nivel 10 de Bandit.

**Para ir más allá**

- [ ] Encuentras todos los archivos `.conf` de `/etc` que contienen una palabra concreta.
- [ ] Escribes un script de Bash que recorre los archivos de una carpeta y hace algo con cada uno.
- [ ] Has superado el nivel 20 de Bandit.

---

[← Etapa 0](00-antes-de-empezar.md) · [Índice](../README.md) · [Siguiente: Redes →](02-redes.md)
