🚀 Guía de Instalación: Entorno Todo en Uno con Laragon (Windows)
¡Hola! Para construir nuestro proyecto web, necesitamos convertir tu computadora en un servidor local. Para los usuarios de Windows, usaremos Laragon, una herramienta increíble que instala todo lo que necesitamos de un solo golpe.

1. Descargar Laragon Full (Versión 6)
Vamos a descargar la versión completa porque ya incluye PHP, nuestra base de datos (MySQL) y herramientas clave como Node, Composer y Git.

Ve a mi drive personal: [Drive](https://drive.google.com/drive/folders/1pZoI1g5kGxijgxSbm6ehFh6m7-N8a_tR?usp=sharing)

Busca la carpeta "Laragon" y descárgalo.

2. El Proceso de Instalación
Ejecuta el archivo .exe que acabas de descargar.

Ruta de instalación: Deja la que viene por defecto, que es C:\laragon. (Es muy importante no instalarlo en carpetas raras o con espacios en el nombre).

¡Paso Clave! (Preferencias): Llegarás a una ventana con tres casillas de verificación. Asegúrate de marcar al menos estas dos:

✅ Run Laragon when Windows starts (Opcional, pero cómodo).

✅ Auto virtual hosts (¡Obligatorio! Esto hará que tus proyectos tengan enlaces bonitos como http://mi-taller.test).

Haz clic en "Install" y espera a que termine.

3. Arrancar los motores
Abre Laragon. Verás una ventana muy limpia y sencilla.

Haz clic en el botón grande que dice "Start All" (Iniciar Todo).

Atención aquí: La primera vez que lo hagas, el Firewall de Windows (una pantalla azul o blanca de seguridad) te pedirá permisos para Apache (el servidor web) y MySQL (la base de datos). Debes darle a "Permitir acceso" en ambas ventanas, o tu código no funcionará.

4. La Magia de Laragon (Verificación)
Vamos a comprobar que todo funciona:

En la ventana de Laragon, haz clic en el botón "Root". Esto abrirá la carpeta C:\laragon\www.

Todo lo que pongas en esta carpeta será tu página web. Crea una nueva carpeta ahí dentro llamada taller.

Ahora abre tu navegador (Chrome, Edge, etc.) y escribe esta dirección: http://mi-portfolio.test

Si ves una página en blanco (o un índice), ¡felicidades! Tu servidor local está funcionando perfectamente.

💡 El "Súper Poder" de Laragon: La Terminal
Laragon incluye su propia consola profesional (llamada Cmder). Si haces clic en el botón "Terminal" dentro de Laragon, tendrás acceso directo a comandos como php, npm, git y composer sin tener que configurar nada más. ¡Úsala durante las clases!