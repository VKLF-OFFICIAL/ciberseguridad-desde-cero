# Etapa 0: Ética, ley y tu laboratorio

[← Volver al índice](../README.md) · [Siguiente: Linux →](01-linux.md)

## La regla que no se rompe

Atacar un sistema sin permiso es delito, aunque sea "para probar" y aunque no rompas nada. En España, el Código Penal castiga el acceso no autorizado a sistemas (art. 197 bis) y los daños informáticos (art. 264). Casi todos los países tienen leyes parecidas.

Puedes practicar en:

- **Tus propias máquinas virtuales**, dentro de tu laboratorio.
- **Plataformas creadas para ello**, como TryHackMe, Hack The Box, OverTheWire o PortSwigger, siempre respetando sus normas.
- **Programas de bug bounty**, solo dentro del alcance (*scope*) que publica cada programa.

No puedes practicar en la web de tu instituto, la wifi del vecino, el router de tu trabajo o la cuenta de un amigo, aunque te dé permiso de palabra. Si algún día haces auditorías reales, el permiso tiene que estar por escrito.

## Qué ordenador necesitas

- **Memoria:** 8 GB de RAM como mínimo, 16 GB para ir con soltura.
- **Disco:** 60 GB libres.
- **Virtualización:** activada en la BIOS (suele llamarse *Intel VT-x* o *AMD-V*).

No necesitas un ordenador potente ni comprar nada.

## Monta tu laboratorio

Un laboratorio es un conjunto de máquinas virtuales: ordenadores simulados dentro del tuyo que puedes romper sin miedo.

1. Instala [VirtualBox](https://www.virtualbox.org), que es gratuito.
2. Descarga la [máquina virtual de Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines) ya preparada para VirtualBox. Es la distribución de Linux más usada en hacking ético.
3. Impórtala en VirtualBox y arráncala.
4. Haz una **instantánea** (*snapshot*) recién instalada. Si rompes algo, vuelves a ese punto en segundos.

Más adelante añadirás máquinas "víctima", vulnerables a propósito, como [Metasploitable 2](https://www.vulnhub.com/entry/metasploitable-2,29/).

> **Importante:** las máquinas vulnerables nunca deben estar expuestas a internet. Configúralas en red **NAT** o **Red interna** de VirtualBox, nunca en **Adaptador puente** si estás en una red que no controlas.

## Cómo estudiar

- **Apuntes propios:** una carpeta de archivos Markdown o una libreta. Escribe qué hiciste, qué falló y cómo lo resolviste.
- **Busca antes de preguntar:** copia el error exacto en el buscador. Casi siempre alguien lo ha tenido antes.
- **Pregunta bien:** cuenta qué intentabas, qué hiciste, qué error sale y qué has probado ya.
- **Frustrarse es normal:** atascarse forma parte del aprendizaje. Si llevas mucho rato, descansa y vuelve.

## Has terminado cuando…

- [ ] Explicas con tus palabras qué puedes atacar y qué no.
- [ ] Tienes VirtualBox instalado y Kali arranca.
- [ ] Sabes crear una instantánea y volver a ella.
- [ ] Tienes un sitio para tus apuntes.
