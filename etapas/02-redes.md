# Etapa 2: Redes

[← Etapa 1](01-linux.md) · [Índice](../README.md) · [Siguiente: Python →](03-python.md)

## Por qué

Casi todos los ataques viajan por una red. Si no sabes qué es un puerto o cómo funciona DNS, no entenderás qué hace una herramienta ni por qué falla.

## Qué aprender

- [ ] Los modelos OSI y TCP/IP, y para qué sirve cada capa.
- [ ] Direcciones IP, máscaras y subredes: calcular red, broadcast y número de equipos.
- [ ] Direcciones privadas y públicas, y qué hace NAT.
- [ ] Qué hacen un router, un switch y un punto de acceso.
- [ ] Puertos, TCP y UDP, y el saludo de tres pasos de TCP.
- [ ] Los protocolos más comunes: ARP, DHCP, DNS, HTTP, HTTPS, SSH, FTP y SMB.
- [ ] Herramientas: `ping`, `traceroute`, `ip a`, `ss`, `dig`, `curl` y Wireshark.
- [ ] Un primer contacto con `nmap`, **solo contra tu laboratorio**.

## Lectura

- [**Libros de Alejandro Corletti**](https://www.darfe.es) **(ES)**: varios libros gratuitos sobre seguridad en redes, escritos a partir de sus charlas, que también están en YouTube. Empieza por los de la serie *Ciberseguridad paso a paso*.
- [**Cisco Networking Academy: Networking Basics**](https://netacad.com/courses/networking-basics): curso gratuito, solo requiere registro. Comprueba qué idiomas ofrece.
- [**Guía de usuario de Wireshark**](https://www.wireshark.org/docs/wsug_html_chunked/): para aprender a capturar y filtrar tráfico, en inglés.

## Vídeo de apoyo

- [**NetworkChuck**](https://www.youtube.com/@NetworkChuck): explicaciones de redes amenas y visuales, en inglés.

## Práctica

- **Wireshark en tu propio ordenador:** captura mientras abres una web y busca la consulta DNS, el saludo TCP y la petición HTTP.
- **Subredes a mano:** haz ejercicios con papel hasta que te salgan solos. Busca "ejercicios de subnetting" y comprueba tus resultados con una calculadora de subredes.
- **TryHackMe:** las salas de redes de la ruta *Pre Security* en [tryhackme.com](https://tryhackme.com).
- **nmap en tu laboratorio:** escanea Metasploitable 2 desde Kali e intenta explicar qué es cada servicio que aparece.

## Has terminado cuando…

- [ ] Explicas paso a paso qué ocurre desde que escribes una dirección en el navegador hasta que ves la página.
- [ ] Calculas sin ayuda la red, el broadcast y los equipos posibles de `192.168.10.0/26`.
- [ ] Encuentras en Wireshark un saludo TCP y una consulta DNS.
- [ ] Explicas la diferencia entre los puertos 80 y 443, y entre TCP y UDP.
- [ ] Interpretas la salida de un escaneo básico de `nmap`.
