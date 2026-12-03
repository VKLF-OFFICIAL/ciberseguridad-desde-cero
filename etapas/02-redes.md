# Etapa 2: Redes y criptografía básica

[← Etapa 1](01-linux.md) · [Índice](../README.md) · [Siguiente: Python →](03-python.md)

## Por qué

Casi todos los ataques viajan por una red. Si no sabes qué es un puerto o cómo funciona DNS, no entenderás qué hace una herramienta ni por qué falla. Y sin unas nociones de criptografía no entenderás qué protege HTTPS ni cómo se guardan las contraseñas.

## Recorrido mínimo gratuito

- **Lectura:** [*Aprendiendo Ciberseguridad paso a paso*](https://darfe.es/libros-ciberseguridad/), de Alejandro Corletti **(ES)**, o el curso [*Networking Basics*](https://netacad.com/courses/networking-basics) de Cisco.
- **Práctica:** amplía tu laboratorio con una máquina vulnerable y captura su tráfico con Wireshark.
- **Resultado comprobable:** entre tus dos capturas encuentras el saludo TCP, una petición HTTP y una consulta DNS.

## Qué aprender

**Redes**

- [ ] Los modelos OSI y TCP/IP, y para qué sirve cada capa.
- [ ] Direcciones IP, máscaras y subredes: calcular la red, el *broadcast* y el número de equipos.
- [ ] Direcciones privadas y públicas, y qué hace NAT.
- [ ] Qué hacen un router, un switch y un punto de acceso.
- [ ] Puertos, TCP y UDP, y el saludo de tres pasos de TCP.
- [ ] Los protocolos más comunes: ARP, DHCP, DNS, HTTP, HTTPS, SSH, FTP y SMB.
- [ ] Herramientas: `ping`, `traceroute`, `ip a`, `ss`, `dig`, `curl` y Wireshark.
- [ ] Un primer contacto con `nmap`, **solo contra tu laboratorio**.

**Criptografía básica**

- [ ] La diferencia entre **cifrar** (se puede descifrar con la clave) y calcular un **hash** (está diseñado para que no se pueda recuperar el dato original, aunque sí se pueden probar conjeturas).
- [ ] Cifrado simétrico (una clave) y asimétrico (clave pública y clave privada).
- [ ] Qué es un certificado y qué garantiza el candado del navegador: que hablas con el dominio que ves y que la conexión va cifrada. No garantiza que la web sea honrada: una web fraudulenta también puede tener candado.
- [ ] Qué hace TLS, el protocolo que convierte HTTP en HTTPS.

**Cómo se ve una petición web**

- [ ] Qué son la URL, el método (`GET`, `POST`), el código de respuesta (`200`, `404`…) y las cabeceras.

## Lectura

- [**Libros de Alejandro Corletti**](https://darfe.es/libros-ciberseguridad/) **(ES)**: libros gratuitos sobre seguridad en redes, escritos a partir de sus charlas, que también están en YouTube. Empieza por *Aprendiendo Ciberseguridad paso a paso* y sigue con *Seguridad en Redes*. Para descargarlos te piden nombre y correo.
- [**Cisco Networking Academy: Networking Basics**](https://netacad.com/courses/networking-basics): curso gratuito, solo requiere registro. Comprueba qué idiomas ofrece.
- [**Guía de usuario de Wireshark**](https://www.wireshark.org/docs/wsug_html_chunked/): para aprender a capturar y filtrar tráfico, en inglés.
- [**Herramientas de desarrollo del navegador**](https://developer.mozilla.org/es/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) **(ES)**: guía de MDN para la práctica de peticiones web.

## Vídeo de apoyo

- [**NetworkChuck**](https://www.youtube.com/@NetworkChuck): explicaciones de redes amenas y visuales, en inglés.
- [**Professor Messer: Security+**](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/): curso gratuito en vídeo, en inglés. Busca los vídeos de criptografía. El examen es de pago, pero los vídeos no.

## Amplía tu laboratorio

Ahora añadirás **Metasploitable 2**, una máquina vulnerable a propósito, en una red aislada. Configúrala exactamente así:

| Máquina | Adaptador 1 | Adaptador 2 |
|---|---|---|
| Kali | NAT (para tener internet) | Adaptador solo-anfitrión |
| Metasploitable 2 | Adaptador solo-anfitrión | Ninguno |

La red **solo-anfitrión** conecta las máquinas virtuales entre sí y con tu ordenador, pero no con internet ni con el resto de tu casa. VirtualBox reparte las direcciones IP en esa red automáticamente.

> **Nunca** conectes Metasploitable con *NAT* ni *Red NAT*, porque podría conectarse a internet, ni con *Adaptador puente*, porque quedaría dentro de la red de tu casa.

1. **Apaga Kali.** La red solo se puede cambiar con la máquina apagada.
2. **Prepara la red solo-anfitrión.** En VirtualBox, abre **Archivo → Herramientas → Administrador de red** (*Network Manager*). En la pestaña de redes solo-anfitrión (*Host-only Networks*) debe haber una red. Si no hay ninguna, créala. Comprueba que tiene el servidor DHCP activado y apunta su nombre.
3. **Descarga Metasploitable 2** desde [VulnHub](https://www.vulnhub.com/entry/metasploitable-2,29/) y descomprime el `.zip`. Dentro hay un disco `.vmdk`.
4. **Crea la máquina.** En VirtualBox, crea una máquina nueva: tipo **Linux**, versión **Other Linux (32-bit)**, 512 MB de memoria. Cuando pregunte por el disco duro, elige **usar un archivo de disco duro virtual existente** y selecciona el `.vmdk`. Si el asistente solo te deja crear un disco nuevo, cambia al **modo experto**: ahí aparece esa opción.
5. **Configura la red** de cada máquina como en la tabla. En los adaptadores solo-anfitrión, elige **la misma red por su nombre** en las dos máquinas.
6. **Comprueba Metasploitable antes de usarla.** En su configuración de red, solo debe estar habilitado el adaptador 1, en solo-anfitrión.
7. **Arráncala.** El usuario y la contraseña son `msfadmin` / `msfadmin`. Escribe `ifconfig` y apunta la dirección IPv4 (`inet addr`) de la interfaz `eth0`. En los ejemplos de esta guía, sustituye `IP_DE_METASPLOITABLE` por esa dirección.

**Comprueba que funciona:**

- Desde Kali, `ping -c 3 IP_DE_METASPLOITABLE` debe responder.
- Desde Metasploitable, `route -n` no debe mostrar ninguna línea que empiece por `0.0.0.0`. Esa sería la ruta predeterminada, la que usaría para salir hacia internet.
- Como prueba extra, desde Metasploitable, `ping -c 3 8.8.8.8` **no** debe responder.

Si algo de esto falla, revisa la configuración de red antes de seguir.

## Práctica

- **Captura tu primer tráfico.** Hazlo en dos capturas desde Kali:
  1. **TCP y HTTP.** Ejecuta `ip route get IP_DE_METASPLOITABLE`: la palabra que va detrás de `dev` es la interfaz que debes capturar (normalmente `eth1`). Abre Wireshark, empieza a capturar en esa interfaz y ejecuta `curl http://IP_DE_METASPLOITABLE/`. Busca el saludo TCP (`SYN`, `SYN-ACK`, `ACK`) y la petición `GET`.
  2. **DNS.** Empieza otra captura en la interfaz `any` (todas), ejecuta `dig example.com` y escribe `dns` en la barra de filtro de Wireshark. Verás la consulta y la respuesta.
- **Compara con tu navegación real.** Captura mientras abres una web cualquiera. Verás mucho tráfico cifrado (HTTPS) y quizá no veas la consulta DNS. Intenta explicar por qué: esa explicación también es aprendizaje.
- **Peticiones web en el navegador.** Pulsa F12, abre la pestaña **Red** y recarga una página. En la primera petición, identifica la URL, el método, el código de respuesta y una cabecera.
- **Hash en la práctica.** En Kali, crea un archivo de texto y calcula `sha256sum archivo`. Cambia una sola letra y vuelve a calcularlo: el resultado cambia por completo.
- **Subredes a mano.** Haz ejercicios con papel y comprueba los resultados con una calculadora de subredes.
- **nmap en tu laboratorio.** Ejecuta `nmap IP_DE_METASPLOITABLE` desde Kali y busca qué es cada servicio que aparece. Por defecto, `nmap` prueba los 1000 puertos TCP más habituales.
- **TryHackMe** (*gratuito en parte*): las salas de redes de la ruta *Pre Security* en [tryhackme.com](https://tryhackme.com).

## Has terminado cuando…

**Imprescindible**

- [ ] Explicas paso a paso qué ocurre desde que escribes una dirección en el navegador hasta que ves la página.
- [ ] Kali ve a Metasploitable y Metasploitable no tiene salida a internet.
- [ ] Encuentras en Wireshark un saludo TCP, una petición HTTP y una consulta DNS.
- [ ] Explicas la diferencia entre cifrar y calcular un hash.

**Para ir más allá**

- [ ] Calculas sin ayuda la red, el *broadcast* y los equipos posibles de `192.168.10.0/26`.
- [ ] Explicas por qué no viste la consulta DNS, o la petición en claro, al navegar por una web real.
- [ ] Interpretas la salida de un escaneo básico de `nmap`.

---

[← Etapa 1](01-linux.md) · [Índice](../README.md) · [Siguiente: Python →](03-python.md)
