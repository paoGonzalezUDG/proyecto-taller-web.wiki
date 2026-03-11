📦 Guía: Instalando Node.js y Composer (Los Motores de tu Código)
¡Hola! Cuando construimos proyectos web profesionales, no escribimos absolutamente todo el código desde cero. Usamos "paquetes" o librerías que otros programadores ya hicieron (por ejemplo, código para generar PDFs, para conectar a bases de datos o para dar estilos bonitos).

Para descargar y gestionar todas esas herramientas en nuestro proyecto, necesitamos usar Gestores de Paquetes. Piensa en ellos como la "App Store" o "Google Play", pero para tu código.

En este taller usaremos dos:

NPM (viene con Node.js): Nos servirá para descargar herramientas del ecosistema de JavaScript y Frontend.

Composer: Es el gestor oficial para el ecosistema de PHP (nuestro Backend).

🚨 ¡Aviso Importante para usuarios de Windows!
Si seguiste nuestra guía anterior e instalaste Laragon Full, ¡te tengo excelentes noticias! Tú ya tienes Node.js, NPM y Composer instalados. > Solo tienes que abrir Laragon, hacer clic en el botón "Terminal" y puedes saltar directamente a la sección de "Comprobación Final" al final de esta página.

1. Instalación para Mac, Linux (o Windows sin Laragon)
Si no estás usando Laragon, deberás instalar ambos motores manualmente. Es muy sencillo:

A. Instalando Node.js (y NPM)

Ve a la página oficial: [nodejs.org](https://nodejs.org/)

Descarga la versión que dice "LTS" (Long Term Support). Es la versión más estable y la que menos dolores de cabeza te dará.

Ejecuta el instalador y dale "Siguiente" a todo. No necesitas cambiar ninguna configuración especial.

B. Instalando Composer (Para PHP)
Nota: Debes tener PHP instalado en tu computadora (vía XAMPP, MAMP o nativo) antes de hacer este paso.

En Windows (sin Laragon): Ve a [getcomposer.org/download](https://getcomposer.org/download/), descarga el archivo Composer-Setup.exe y ejecútalo. El instalador buscará automáticamente dónde está tu archivo php.exe.

En Mac: Abre tu aplicación de Terminal y pega estos comandos uno por uno (puedes copiarlos directamente de la [página oficial de Composer](https://getcomposer.org/download/)):

Bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer
(El último comando te pedirá la contraseña de tu Mac para hacerlo un comando global).

2. Comprobación Final ✅
Vamos a asegurarnos de que tu terminal ya reconoce estos nuevos "superpoderes".

Abre tu terminal (la de Laragon, Git Bash o la terminal de Mac) y escribe estos tres comandos, presionando Enter después de cada uno:

Bash
node -v
npm -v
composer -v
Si node -v y npm -v te devuelven un número (ej. v20.x.x), ¡Node está listo!

Si composer -v te dibuja la palabra "Composer" con letras gigantes hechas de símbolos ASCII, ¡tu entorno PHP está perfecto!

¡Felicidades! Tienes una computadora configurada al nivel de cualquier desarrollador web profesional. Nos vemos en la primera clase. 🚀

Errores

![7zip o Winrar no estan instalados](https://github.com/user-attachments/assets/6ed09fb7-af95-4df6-9203-02cc7fb2b765)

[NodeJS término npm no sé reconoce como nombre de un cmdlet](https://www.youtube.com/shorts/mKwI95AtunA)

[No se puede ejecutar el código "npm-install" en Visual Studio Code](https://www.youtube.com/watch?v=t9_ziPwYUWI)