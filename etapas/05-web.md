# Etapa 5: Seguridad web

[← Etapa 4](04-hacking-practico.md) · [Índice](../README.md) · [Siguiente: Qué hacer después →](06-siguientes-pasos.md)

## Por qué

Casi todas las empresas tienen aplicaciones web, y es donde más fallos se encuentran. También es la base para el bug bounty.

## Qué aprender

- [ ] HTTP a fondo: métodos, cabeceras, códigos de estado, cookies y sesiones.
- [ ] Lo básico de HTML y JavaScript, lo justo para leer una página.
- [ ] Usar [Burp Suite Community](https://portswigger.net/burp/communitydownload), que es gratuito: proxy, *Repeater* e *Intruder*.
- [ ] Las vulnerabilidades del [OWASP Top 10](https://owasp.org/Top10/):
  - [ ] Inyección SQL (SQLi).
  - [ ] Cross-Site Scripting (XSS).
  - [ ] Fallos de control de acceso, como IDOR.
  - [ ] Fallos de autenticación y de gestión de sesiones.
  - [ ] Path traversal e inclusión de archivos.
  - [ ] Subida de archivos insegura.
  - [ ] SSRF y CSRF.

## Lectura

- [**PortSwigger Web Security Academy**](https://portswigger.net/web-security): el mejor recurso gratuito de seguridad web. Cada tema tiene explicación escrita y laboratorios. Es el núcleo de esta etapa.
- [**OWASP Top 10**](https://owasp.org/Top10/): los fallos más comunes y cómo se previenen.
- [**OWASP Web Security Testing Guide**](https://owasp.org/www-project-web-security-testing-guide/): la metodología profesional para auditar aplicaciones web. Úsala como referencia.

## Vídeo de apoyo

- [**Hacker101**](https://www.hacker101.com/videos): vídeos gratuitos de HackerOne sobre seguridad web, con un CTF propio.

## Práctica

- **Laboratorios de PortSwigger:** empieza por los de nivel *Apprentice* de cada tema.
- [**OWASP Juice Shop**](https://owasp.org/www-project-juice-shop/): una tienda web vulnerable a propósito para tu laboratorio.
- [**DVWA**](https://github.com/digininja/DVWA): aplicación vulnerable con niveles de dificultad.
- [**OverTheWire: Natas**](https://overthewire.org/wargames/natas/): juego por niveles de seguridad web.

## Has terminado cuando…

- [ ] Interceptas y modificas peticiones con Burp sin pensarlo.
- [ ] Explicas y explotas en tu laboratorio una SQLi, un XSS y un fallo de control de acceso.
- [ ] Has completado los laboratorios *Apprentice* de los temas principales de PortSwigger.
- [ ] Explicas a un programador cómo arreglar cada fallo que encuentras.
