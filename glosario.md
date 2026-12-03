# Glosario

[← Índice](README.md)

Las palabras que vas a oír desde el primer día, en orden alfabético.

- **Alcance (*scope*):** lo que tienes autorización para probar en una auditoría o un programa de *bug bounty*. Todo lo que queda fuera está prohibido.
- **Anfitrión (*host*):** tu ordenador real, el que ejecuta las máquinas virtuales.
- **Autorización:** permiso de quien controla un sistema para probar su seguridad. En el trabajo profesional, siempre por escrito.
- **Blue team:** el equipo que defiende: detecta, analiza y responde a ataques.
- **Bug bounty:** programas en los que una empresa paga por encontrar fallos en sus sistemas.
- **Cabecera (*header*):** información extra que acompaña a una petición o respuesta web, como el tipo de navegador o las *cookies*.
- **Certificado:** documento digital que vincula una clave con un dominio. El navegador lo comprueba para asegurarse de que hablas con ese dominio y no con un impostor. Es lo que hay detrás del candado. Ojo: una web fraudulenta también puede tener su certificado y su candado.
- **Cifrado:** transformar datos para que solo pueda leerlos quien tiene la clave. Se puede deshacer con la clave correcta.
- **Cookie:** pequeño dato que una web guarda en tu navegador, por ejemplo para recordar que has iniciado sesión.
- **CTF (*Capture The Flag*):** competición de retos de seguridad. Cada reto esconde una "bandera" (un texto) que demuestra que lo has resuelto.
- **CVE:** identificador público de una vulnerabilidad conocida, por ejemplo `CVE-2021-44228`.
- **Enumeración:** reunir en detalle información sobre un sistema: usuarios, servicios, versiones, carpetas.
- **Escalada de privilegios:** pasar de un usuario con pocos permisos a uno con más, normalmente administrador o `root`.
- **Exploit:** código o técnica que aprovecha una vulnerabilidad.
- **Fuerza bruta:** probar muchas contraseñas hasta dar con la buena.
- **Hash:** resultado de pasar un dato por una función diseñada para que, a partir del resultado, sea inviable recuperar el dato original. Un mismo dato siempre da el mismo hash, y un cambio mínimo da uno totalmente distinto. Por eso se pueden probar conjeturas: si el hash de una contraseña probada coincide con el guardado, has encontrado una contraseña que el sistema aceptará.
- **Hash de contraseñas:** las contraseñas no deben guardarse tal cual. Se guardan con funciones lentas, diseñadas para ello, y un valor aleatorio distinto para cada una (la "sal"), para que sean difíciles de romper.
- **Instantánea (*snapshot*):** copia del estado de una máquina virtual a la que puedes volver.
- **Máquina virtual:** un ordenador simulado dentro del tuyo.
- **OSINT:** obtener información a partir de fuentes públicas, como webs, redes sociales o registros.
- **Payload:** la parte del exploit que hace algo una vez dentro, por ejemplo abrir una *shell*.
- **Pentesting (prueba de intrusión):** auditar un sistema con autorización para encontrar sus fallos y explicar cómo arreglarlos.
- **Phishing:** engañar a alguien, normalmente por correo o mensaje, para que entregue datos o ejecute algo.
- **Proxy:** programa que se pone en medio de una comunicación. Burp Suite actúa como proxy entre tu navegador y la web para que veas y modifiques las peticiones.
- **Puerto:** número que identifica un servicio en un equipo. Por convención, el 22 suele ser SSH y el 443, HTTPS, pero un servicio puede usar cualquier puerto.
- **Red team:** el equipo que simula a un atacante real para comprobar si una organización detecta y responde a los ataques.
- **Registro (*log*):** archivo donde un programa o sistema anota lo que ocurre, como cada acceso a una web.
- **Reverse shell:** conexión en la que la máquina atacada se conecta a la tuya y te da una *shell*.
- **Shell:** el programa que interpreta las órdenes que escribes, como Bash.
- **SQLi (inyección SQL):** fallo que permite meter órdenes propias en las consultas a una base de datos.
- **Terminal:** la ventana desde la que escribes órdenes. Dentro funciona una *shell*.
- **Vulnerabilidad:** fallo de un sistema que se puede aprovechar.
- **Writeup:** explicación escrita de cómo resolviste un reto o una máquina.
- **XSS (*Cross-Site Scripting*):** fallo que permite ejecutar JavaScript propio en la página que ve otra persona.
- **Zero-day (0-day):** vulnerabilidad que aún no conoce el fabricante y no tiene parche.
