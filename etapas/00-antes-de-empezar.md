# Etapa 0: Ética, seguridad personal y tu laboratorio

[← Índice](../README.md) · [Siguiente: Linux →](01-linux.md)

## Por qué

Antes de aprender a atacar necesitas tres cosas: saber dónde puedes practicar, proteger tus propias cuentas y tener un sitio seguro donde romper cosas.

## Recorrido mínimo gratuito

- **Lectura:** esta página entera.
- **Práctica:** monta Kali Linux en VirtualBox.
- **Resultado comprobable:** abres una terminal dentro de Kali, creas una carpeta y la vuelves a encontrar.

## La regla: solo con autorización

**Practica solo donde quien controla el sistema haya autorizado esa actividad, y respeta sus límites.**

Puedes practicar en:

- **Tus propias máquinas virtuales**, dentro de tu laboratorio.
- **Plataformas creadas para ello**, como TryHackMe, Hack The Box, OverTheWire o PortSwigger, siempre siguiendo sus normas.
- **Programas de *bug bounty***, solo dentro del alcance (*scope*) que publica cada programa.

No vale que un amigo te deje "probar" su cuenta de una red social: la cuenta es suya, pero la plataforma no es suya y no te ha autorizado. Lo mismo pasa con la web de tu centro de estudios, la wifi del vecino o la red de tu trabajo.

En España, el Código Penal castiga, entre otras cosas, acceder sin autorización a un sistema saltándose sus medidas de seguridad (art. 197 bis) y, sin autorización, borrar, dañar o inutilizar datos o sistemas ajenos, o interrumpir su funcionamiento, cuando el resultado es grave (arts. 264 y siguientes). Casi todos los países tienen leyes parecidas. Esto es un resumen para que entiendas el riesgo, no asesoramiento legal.

En el trabajo profesional, la autorización siempre se pone **por escrito**: qué se puede probar, cómo, cuándo y qué queda fuera.

## Protege tus cuentas

Vas a abrir cuentas en varias plataformas y a publicar apuntes. Empieza con buenos hábitos:

- **Una contraseña distinta para cada sitio.** Si filtran una, las demás siguen a salvo.
- **Usa un gestor de contraseñas**, como [Bitwarden](https://bitwarden.com), que tiene versión gratuita. Él recuerda las contraseñas por ti.
- **Activa la verificación en dos pasos** (2FA) donde puedas, sobre todo en tu correo.
- **Antes de publicar** capturas, apuntes o *writeups*, quita contraseñas, *cookies*, claves y datos personales.

## Qué ordenador necesitas para el laboratorio

- **Memoria:** 8 GB de RAM como mínimo, 16 GB para ir con soltura.
- **Disco:** 60 GB libres.
- **Procesador:** Intel o AMD de 64 bits (x86-64), con la virtualización activada en la BIOS (suele llamarse *Intel VT-x* o *AMD-V*). Busca en internet "activar virtualización" junto al modelo de tu ordenador. Los equipos con procesador ARM, como los Mac con chip Apple, no sirven para este montaje tal como está escrito.

**Si tu ordenador no cumple esto**, puedes empezar igual. Funcionan sin laboratorio:

- Las lecturas de las etapas 1 y 2.
- El juego [Bandit](https://overthewire.org/wargames/bandit/), que se juega por SSH desde la terminal de Windows, macOS o Linux.
- La [Web Security Academy](https://portswigger.net/web-security).

Sigue con eso y deja pendientes las prácticas que usan Kali o Metasploitable. Cuando tengas un equipo compatible, vuelve a esta página y monta el laboratorio.

## Monta tu laboratorio

Una **máquina virtual** es un ordenador simulado que funciona dentro del tuyo, que es el **anfitrión**. Puedes romperla sin miedo: si algo sale mal, una instantánea la devuelve a un estado anterior. Las instantáneas solo restauran la máquina virtual, no los archivos de tu ordenador. Eso sí, la máquina virtual puede comunicarse con otros equipos según cómo configures su red. Por eso la red del laboratorio se monta con cuidado.

1. **Instala [VirtualBox](https://www.virtualbox.org)**, que es gratuito.
2. **Instala [7-Zip](https://www.7-zip.org)** si usas Windows. Lo necesitas para descomprimir Kali.
3. **Descarga Kali Linux** en su versión para VirtualBox, desde la [página oficial](https://www.kali.org/get-kali/#kali-virtual-machines). Es un archivo `.7z` grande.
4. **Descomprímelo** con 7-Zip. Obtendrás una carpeta con un archivo `.vbox`.
5. **En VirtualBox**, ve a **Máquina → Añadir** (en algunas versiones se llama **Abrir**) y elige ese archivo `.vbox`. La [guía oficial de Kali](https://www.kali.org/docs/virtualization/import-premade-virtualbox/) lo explica con capturas.
6. **Arranca la máquina.** El usuario y la contraseña son `kali` / `kali`.
7. **Haz una instantánea** (*snapshot*) desde VirtualBox. Si algún día rompes algo, vuelves a ese punto en segundos.

De momento, deja la red como viene (NAT). En la [etapa 2](02-redes.md) añadirás una máquina vulnerable en una red aislada.

## Tu primera sesión

Dentro de Kali, abre la aplicación **Terminal** y escribe, pulsando Intro después de cada línea:

```bash
mkdir mis-apuntes
ls
```

`mkdir` crea una carpeta y `ls` muestra lo que hay. Si ves `mis-apuntes` en la lista, tu laboratorio funciona.

## Cómo estudiar

- **Apuntes propios:** una carpeta de archivos de texto o una libreta. Apunta qué hiciste, qué falló y cómo lo resolviste.
- **Busca antes de preguntar:** copia el error exacto en el buscador.
- **Frustrarse es normal:** atascarse forma parte del aprendizaje.

## Has terminado cuando…

**Imprescindible**

- [ ] Explicas con tus palabras dónde puedes practicar y dónde no.
- [ ] Usas contraseñas distintas y tienes la verificación en dos pasos en tu correo.
- [ ] Kali arranca y has creado la carpeta `mis-apuntes` desde la terminal. Si tu ordenador no sirve para el laboratorio, puedes pasar a la etapa 1 y dejar esto pendiente.

**Para ir más allá**

- [ ] Has creado una instantánea y has vuelto a ella.

---

[← Índice](../README.md) · [Siguiente: Linux →](01-linux.md)
