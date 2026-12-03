# Etapa 4: Hacking práctico

[← Etapa 3](03-python.md) · [Índice](../README.md) · [Siguiente: Seguridad web →](05-web.md)

## Por qué ahora

Con Linux, redes y algo de programación ya entiendes qué hacen las herramientas. Ahora toca aprender el método de una auditoría y practicarlo muchas veces.

## Recorrido mínimo gratuito

- **Vídeo y lectura:** [Ethical Hacking in 15 Hours](https://www.youtube.com/watch?v=3FNYvj2U0HM), de TCM Security, con [HackTricks](https://book.hacktricks.wiki) como consulta.
- **Práctica:** Metasploitable 2, que ya tienes en tu laboratorio.
- **Resultado comprobable:** consigues acceso a Metasploitable y escribes un informe de ese hallazgo con los cinco apartados que se explican abajo.

## La metodología de una auditoría

1. **Autorización y alcance:** qué se puede probar, cómo, cuándo y cuándo hay que parar. Sin esto no se empieza.
2. **Reconocimiento:** reunir información sobre el objetivo.
3. **Escaneo y enumeración:** descubrir qué servicios hay y qué versiones usan.
4. **Explotación:** aprovechar un fallo para demostrar que existe.
5. **Escalada de privilegios**, si el alcance lo permite: pasar de usuario normal a administrador (`root`).
6. **Informe:** qué encontraste, qué impacto tiene y cómo arreglarlo.

Una auditoría no consiste en "entrar" a toda costa. Puede terminar con un fallo bien documentado y una corrección que se pueda comprobar. El informe es lo que distingue a un profesional.

## Qué aprender

- [ ] `nmap` a fondo: tipos de escaneo, detección de versiones y scripts.
- [ ] Descubrir rutas web ocultas con `gobuster` o `ffuf`.
- [ ] Usar `netcat` y entender qué es una *reverse shell*.
- [ ] Buscar exploits públicos con `searchsploit` y entender qué hacen antes de lanzarlos.
- [ ] Usar Metasploit, sabiendo qué hace por debajo para no depender de él.
- [ ] Romper contraseñas de tu laboratorio con `john` o `hashcat`, y entender por qué algunas se rompen y otras no.
- [ ] Escalar privilegios en Linux: permisos SUID, `sudo` mal configurado y tareas programadas.
- [ ] Windows básico: usuarios, permisos, servicios, el visor de eventos y lo esencial de PowerShell.

## Lectura y consulta

- [**HackTricks**](https://book.hacktricks.wiki): enciclopedia gratuita de técnicas, en inglés. No se lee de principio a fin: se consulta cuando la necesitas.
- [**GTFOBins**](https://gtfobins.github.io): cómo se puede abusar de ciertos programas de Linux para escalar privilegios.
- [**Introducción a PowerShell**](https://learn.microsoft.com/es-es/powershell/scripting/learn/ps101/00-introduction) **(ES)**: guía gratuita de Microsoft para el apartado de Windows.

## Vídeo de apoyo

- [**Ethical Hacking in 15 Hours**](https://www.youtube.com/watch?v=3FNYvj2U0HM), de TCM Security: curso completo y gratuito en inglés, de la teoría a la práctica.
- [**S4vitar**](https://www.youtube.com/@s4vitar) **(ES)**: resoluciones de máquinas explicadas paso a paso en español.

## Práctica

Empieza por **Metasploitable 2**: tiene muchos fallos conocidos y ya está en tu laboratorio aislado. Después sigue con:

- [**VulnHub**](https://www.vulnhub.com): máquinas vulnerables gratuitas para tu laboratorio. Conéctalas igual que Metasploitable: solo a la red solo-anfitrión.
- [**Hack The Box: Starting Point**](https://app.hackthebox.com/starting-point) (*gratuito en parte*): máquinas guiadas para principiantes.
- [**TryHackMe**](https://tryhackme.com) (*gratuito en parte*): salas guiadas, ideales para empezar.
- [**picoCTF**](https://picoctf.org): retos tipo CTF gratuitos, pensados para principiantes.
- [**Atenea (CCN-CERT)**](https://atenea.ccn-cert.cni.es) **(ES)**: retos gratuitos del Centro Criptológico Nacional.

## Escribe un informe por cada máquina

Al terminar cada máquina, escribe un informe breve con estos apartados:

1. **Alcance:** qué máquina y qué se permitía hacer.
2. **Evidencia:** qué hiciste y qué viste, con las órdenes y capturas necesarias.
3. **Impacto:** qué podría hacer un atacante real con ese fallo.
4. **Corrección:** cómo se arregla.
5. **Comprobación:** cómo verificar que el arreglo funciona.

Escribirlo te obliga a entender lo que hiciste y, publicado, te sirve de portafolio. Antes de publicar, quita contraseñas y datos personales, y respeta las normas de cada plataforma: Hack The Box, por ejemplo, no permite publicar soluciones de máquinas que siguen activas.

## Has terminado cuando…

**Imprescindible**

- [ ] Has conseguido acceso a Metasploitable y explicas cada paso y por qué funciona.
- [ ] Has escrito el informe de ese hallazgo con sus cinco apartados.

**Para ir más allá**

- [ ] Has entrado en Metasploitable por otras vías, con un informe de cada una.
- [ ] Resuelves máquinas fáciles sin mirar la solución, como mucho alguna pista.
- [ ] Has escalado privilegios en Linux por al menos dos vías distintas.
- [ ] Tienes 10 informes o más.

---

[← Etapa 3](03-python.md) · [Índice](../README.md) · [Siguiente: Seguridad web →](05-web.md)
