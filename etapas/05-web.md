# Etapa 5: Seguridad web

[← Etapa 4](04-hacking-practico.md) · [Índice](../README.md) · [Siguiente: Qué hacer después →](06-siguientes-pasos.md)

## Por qué

Casi todas las empresas tienen aplicaciones web, y es donde más fallos se encuentran. También es la base del *bug bounty*.

## Recorrido mínimo gratuito

- **Lectura y práctica:** [PortSwigger Web Security Academy](https://portswigger.net/web-security), con una cuenta gratuita. Los laboratorios están en su web; para resolverlos usarás Burp Suite Community, que también es gratuito.
- **Resultado comprobable:** completas los laboratorios de nivel *Apprentice* de inyección SQL, XSS y control de acceso.

## Qué aprender

- [ ] HTTP a fondo: métodos, cabeceras, códigos de estado, *cookies* y sesiones.
- [ ] Lo básico de HTML y JavaScript, lo justo para leer una página.
- [ ] Usar Burp Suite Community: proxy, *Repeater* e *Intruder*. Búscalo en el menú de aplicaciones de Kali; si no está, descárgalo gratis desde [su página](https://portswigger.net/burp/communitydownload).
- [ ] Qué es el [OWASP Top 10](https://owasp.org/Top10/2025/): la clasificación de referencia de los riesgos más importantes en aplicaciones web. La edición actual es la de 2025.

**Fallos web que vas a estudiar**

- [ ] Inyección SQL (SQLi).
- [ ] *Cross-Site Scripting* (XSS).
- [ ] Fallos de control de acceso, como IDOR.
- [ ] Fallos de autenticación y de gestión de sesiones.
- [ ] *Path traversal* e inclusión de archivos.
- [ ] Subida de archivos insegura.
- [ ] SSRF y CSRF.

## Lectura

- [**PortSwigger Web Security Academy**](https://portswigger.net/web-security): el mejor recurso gratuito de seguridad web. Cada tema tiene explicación escrita y laboratorios. Es el núcleo de esta etapa.
- [**OWASP Top 10**](https://owasp.org/Top10/2025/): los riesgos más comunes y cómo se previenen.
- [**OWASP Web Security Testing Guide**](https://owasp.org/www-project-web-security-testing-guide/): la metodología profesional para auditar aplicaciones web. Úsala como referencia.

## Vídeo de apoyo

- [**Hacker101**](https://www.hacker101.com/videos): vídeos gratuitos de HackerOne sobre seguridad web, con un CTF propio.

## Práctica

- **Laboratorios de PortSwigger:** empieza por los de nivel *Apprentice* de cada tema. Se abren en su web y los resuelves con tu navegador y Burp.
- [**OverTheWire: Natas**](https://overthewire.org/wargames/natas/): juego por niveles de seguridad web, desde el navegador.
- [**DVWA**](https://github.com/digininja/DVWA): aplicación vulnerable con niveles de dificultad. Metasploitable 2 ya trae una versión antigua: abre `http://IP_DE_METASPLOITABLE/dvwa/` desde Kali.
- [**OWASP Juice Shop**](https://owasp.org/www-project-juice-shop/): una tienda web vulnerable a propósito. Sigue las instrucciones de instalación de su página y úsala solo en tu laboratorio.

## Has terminado cuando…

**Imprescindible**

- [ ] Interceptas una petición con Burp, la modificas en *Repeater* y explicas qué ha cambiado en la respuesta.
- [ ] Has completado los laboratorios *Apprentice* de inyección SQL, XSS y control de acceso.
- [ ] Explicas a un programador cómo arreglar cada uno de esos tres fallos.

**Para ir más allá**

- [ ] Has completado los laboratorios *Apprentice* del resto de fallos de la lista.
- [ ] Has superado el nivel 10 de Natas.
- [ ] Has resuelto retos de Juice Shop de dos o más estrellas.

---

[← Etapa 4](04-hacking-practico.md) · [Índice](../README.md) · [Siguiente: Qué hacer después →](06-siguientes-pasos.md)
