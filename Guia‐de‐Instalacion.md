🛠️ Guía Cero: Preparando tu Entorno de Trabajo
¡Hola! Antes de empezar a tirar código y construir nuestro proyecto, necesitamos preparar nuestras herramientas. Piensa en esto como afilar los cuchillos antes de entrar a la cocina.

Sigue estos pasos en orden. Si te atoras en alguno, ¡no te preocupes! Anota tu duda y la revisaremos en el taller.

1. El Editor de Código: Visual Studio Code (VS Code)
Aquí es donde escribiremos toda la magia. Es gratuito, ligero y el estándar en la industria.

Descarga: Ve a [code.visualstudio.com](https://code.visualstudio.com/) y descarga la versión para tu sistema operativo (Windows/Mac/Linux).

Instalación: Sigue el instalador dando "Siguiente" a todo. Importante en Windows: Asegúrate de marcar las casillas que dicen "Agregar la acción 'Abrir con Code'" (esto te facilitará mucho la vida).

2. Control de Versiones: Git
Git nos permite guardar el historial de nuestro código y trabajar en equipo sin borrar el trabajo del otro.

Windows: >   1. Ve a [git-scm.com/download/win](https://git-scm.com/download/win) y descarga el instalador "64-bit Git for Windows Setup".
2. La instalación tiene muchas pantallas. No cambies nada, solo haz clic en "Next" hasta terminar.

Mac: >   1. Abre la terminal y escribe git --version. Si no lo tienes, la misma Mac te ofrecerá instalarlo mediante "Command Line Tools".

3. El Entorno de JavaScript: Node.js
Node nos permitirá usar NPM (Node Package Manager) para instalar utilidades rápidamente.

Descarga: Ve a [nodejs.org](https://nodejs.org/) y descarga siempre la versión LTS (Long Term Support), es la más estable.

Instalación: Ejecuta el instalador. Es otro clásico de dar "Siguiente" hasta finalizar.

Verificación: Abre tu terminal (o consola de comandos) y escribe node -v. Si te responde con un número (ej. v20.x.x), ¡ya lo tienes!

4. El Servidor Local y PHP: XAMPP
Para que nuestra computadora entienda PHP y podamos usar bases de datos SQL sin configuraciones complejas, usaremos un paquete todo en uno llamado XAMPP.

Descarga: Ve a [apachefriends.org](https://www.apachefriends.org/es/index.html) y descarga la versión para tu sistema.

Instalación: Durante la instalación, te preguntará qué componentes quieres. Asegúrate de que Apache (nuestro servidor web), MySQL (nuestra base de datos SQL) y PHP estén marcados.

Importante: En Windows, instala XAMPP en la ruta por defecto (usualmente C:\xampp).

5. El Gestor de Dependencias de PHP: Composer
Igual que Node tiene NPM, PHP tiene Composer para instalar librerías creadas por otros desarrolladores. (Nota: Debes tener XAMPP instalado antes de este paso).

Windows: Ve a [getcomposer.org/download](https://getcomposer.org/download/), descarga Composer-Setup.exe y ejecútalo. Te pedirá encontrar tu archivo PHP. Usualmente está en C:\xampp\php\php.exe.

Mac: Abre tu terminal y sigue las instrucciones de la misma página de descarga bajo la sección "Command-line installation".

6. Diseño Visual: Figma
Esta es la parte más fácil. No necesitas instalar nada si no quieres.

Ve a [figma.com](https://www.figma.com/) y haz clic en "Get started for free".

Crea tu cuenta usando tu correo de Google o de la universidad. ¡Listo!

✅ Checklist Final
Abre tu terminal (o la consola "Git Bash" si estás en Windows) y escribe estos comandos uno por uno para comprobar que todo está listo:

Bash
git --version
node -v
npm -v
php -v
composer -v
Si todos te devuelven una versión y no un mensaje de error... ¡Estás listo para el taller! 🎉