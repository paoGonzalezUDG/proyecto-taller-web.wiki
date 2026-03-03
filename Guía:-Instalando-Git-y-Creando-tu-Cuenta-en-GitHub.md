🐙 Guía: Instalando Git y Creando tu Cuenta en GitHub
¡Hola! En el mundo real, los desarrolladores no se pasan el código por USB, ni por WhatsApp, ni por Google Drive. Usamos un sistema llamado Git para guardar el historial exacto de nuestros cambios y GitHub para subirlo a la nube y trabajar en equipo sin sobreescribir el trabajo de los demás.

Piensa en Git como la "máquina del tiempo" de tu código, y en GitHub como la "red social" donde lo compartes con tu equipo.

1. Crear tu cuenta en GitHub (La Nube)
Vamos a crear tu perfil profesional. Esto te servirá no solo para este taller, sino como tu portafolio oficial para futuros trabajos.

Ve a [github.com](https://github.com/) y haz clic en "Sign up" (Registrarse).

Sigue la animación espacial e ingresa tu correo. Tip universitario: Si tienes un correo institucional de tu universidad (ej. @alumnos.tu-universidad.edu.mx), ¡úsalo! GitHub tiene un programa llamado Student Developer Pack que te regalará licencias profesionales y herramientas muy útiles más adelante.

Elige una contraseña segura y un nombre de usuario profesional (evita apodos informales; usa variaciones de tu nombre/apellido, por ejemplo: juanperez-dev o jperez-web).

Resuelve el captcha y verifica tu cuenta con el código que te llegará por correo. ¡Listo!

2. Instalar Git (El Motor en tu Computadora)
Nota rápida: Si eres usuario de Windows y ya instalaste Laragon Full siguiendo nuestra guía anterior, ¡sorpresa! Ya tienes Git instalado en tu computadora. Puedes saltar directamente al Paso 3.

Para usuarios de Windows (Si no usas Laragon):

Ve a [git-scm.com/download/win](https://git-scm.com/download/win) y descarga el instalador "64-bit Git for Windows Setup".

Ejecuta el archivo. Vas a ver MUCHAS pantallas de configuración con opciones extrañas. La regla de oro aquí es: No cambies nada. Solo haz clic en "Next" (Siguiente) en todas las pantallas hasta que termine de instalar.

Para usuarios de Mac:

Abre tu aplicación Terminal (búscala en la lupa de Spotlight).

Escribe el comando git --version y presiona la tecla Enter.

Si no lo tienes instalado, tu Mac te abrirá una ventanita ofreciéndote instalar las "Command Line Tools". Acéptalo y sigue los pasos en pantalla.

3. El Paso Crítico: Presentarte ante Git
Ahora que tienes tu cuenta en la nube y el programa en tu compu, necesitamos conectarlos. Git necesita saber quién eres para ponerle tu firma (como autor) a cada línea de código que escribas. Si no haces esto, no podrás subir tu proyecto.

Abre tu terminal (en Windows busca "Git Bash" en tu menú de inicio; en Mac abre la Terminal normal). Escribe estos dos comandos, presionando Enter después de cada uno. Asegúrate de poner tus datos reales y dejar las comillas:

Bash
git config --global user.name "Tu Nombre y Apellido"
git config --global user.email "elcorreo@queusasteengithub.com"
(Ojo: Es vital usar exactamente el mismo correo con el que te registraste en GitHub en el paso 1).

4. Comprobación Final ✅
En esa misma ventana negra de tu terminal, escribe el siguiente comando:

Bash
git config --list
Si entre todo el texto que aparece logras ver tu nombre y tu correo... ¡Felicidades! Ya estás listo para clonar repositorios, hacer commits y mandar tu código a la nube sin perder el trabajo de tus compañeros. 🚀