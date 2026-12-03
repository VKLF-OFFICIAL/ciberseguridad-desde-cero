# Etapa 4: Hacking práctico

[← Etapa 3](03-python.md) · [Índice](../README.md) · [Siguiente: Seguridad web →](05-web.md)

## Por qué ahora

Con Linux, redes y algo de programación ya entiendes qué hacen las herramientas. Ahora toca aprender el método de una auditoría y practicarlo muchas veces.

## La metodología

1. **Reconocimiento:** reunir información sobre el objetivo.
2. **Escaneo y enumeración:** descubrir qué servicios hay y qué versiones usan.
3. **Explotación:** aprovechar un fallo para entrar.
4. **Escalada de privilegios:** pasar de usuario normal a administrador (`root`).
5. **Informe:** explicar qué encontraste y cómo arreglarlo.

El paso 5 es el que distingue a un profesional. No te lo saltes.

## Qué aprender

- [ ] `nmap` a fondo: tipos de escaneo, detección de versiones y scripts.
- [ ] Descubrir rutas web ocultas con `gobuster` o `ffuf`.
- [ ] Usar `netcat` y entender qué es una *reverse shell*.
- [ ] Buscar exploits públicos con `searchsploit` y entender qué hacen antes de lanzarlos.
- [ ] Usar Metasploit, sabiendo qué hace por debajo para no depender de él.
- [ ] Romper contraseñas con `john` o `hashcat`, y entender qué es un hash.
- [ ] Escalar privilegios en Linux: permisos SUID, `sudo` mal configurado y tareas programadas.

## Lectura y consulta

- [**HackTricks**](https://book.hacktricks.wiki): enciclopedia gratuita de técnicas, en inglés. No se lee de principio a fin: se consulta cuando la necesitas.
- [**GTFOBins**](https://gtfobins.github.io): cómo se pueden abusar programas comunes de Linux para escalar privilegios.

## Vídeo de apoyo

- [**Ethical Hacking in 15 Hours**](https://www.youtube.com/watch?v=3FNYvj2U0HM), de TCM Security: curso completo y gratuito en inglés, de la teoría a la práctica.
- [**S4vitar**](https://www.youtube.com/@s4vitar) **(ES)**: resoluciones de máquinas explicadas paso a paso en español.

## Práctica

- [**TryHackMe**](https://tryhackme.com): salas guiadas, con muchas gratuitas. Ideal para empezar.
- [**Hack The Box: Starting Point**](https://app.hackthebox.com/starting-point): máquinas guiadas para principiantes, con varias gratuitas.
- [**VulnHub**](https://www.vulnhub.com): máquinas vulnerables que descargas y usas en tu laboratorio, sin conexión.
- [**picoCTF**](https://picoctf.org): retos tipo CTF pensados para principiantes.
- [**Atenea (CCN-CERT)**](https://atenea.ccn-cert.cni.es) **(ES)**: retos de seguridad del Centro Criptológico Nacional.

## Escribe tus *writeups*

Al terminar cada máquina, escribe cómo lo hiciste: qué probaste, qué falló y qué funcionó. Te obliga a entenderlo y, publicado, sirve de portafolio.

> Respeta las normas de cada plataforma. Hack The Box, por ejemplo, no permite publicar soluciones de máquinas que siguen activas.

## Has terminado cuando…

- [ ] Resuelves máquinas fáciles sin mirar la solución, como mucho alguna pista.
- [ ] Tienes al menos 10 writeups escritos.
- [ ] Explicas cada paso que das y por qué funciona.
- [ ] Has escalado privilegios en Linux por al menos dos vías distintas.
