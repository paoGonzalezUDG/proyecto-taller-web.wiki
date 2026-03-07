📝 Cheat Sheet: Sobreviviendo a Git (Comandos Básicos)
¡Hola! Trabajar con Git por primera vez desde la terminal puede dar un poco de miedo, pero piénsalo de esta forma: Git es como los "puntos de guardado" de un videojuego. Si te equivocas y rompes el código, siempre puedes volver a un punto donde todo funcionaba.

Aquí tienes los comandos que usarás todos los días en el taller. Para ejecutarlos, abre la terminal integrada de tu VS Code (ve al menú superior Terminal > New Terminal).

1. Para empezar a trabajar (El inicio de todo)
Solo usarás uno de estos dos comandos al principio del proyecto:

git init

¿Para qué sirve? Convierte una carpeta normal de tu computadora en un repositorio de Git. Es como decirle a Git: "Oye, empieza a vigilar los cambios de esta carpeta".

git clone [URL-DEL-PROYECTO]

¿Para qué sirve? Descarga un proyecto completo que ya existe en GitHub a tu computadora.

Ejemplo: git clone https://github.com/tu-usuario/proyecto-taller.git

2. El comando más importante: El Radar 📡
git status

¿Para qué sirve? Es tu mejor amigo. Te dice exactamente qué está pasando: qué archivos modificaste, cuáles están listos para guardarse y si hay algún error. ¡Úsalo todo el tiempo si te sientes perdido!

3. El Flujo de Trabajo Diario (El ciclo infinito)
Cada vez que termines una tarea de nuestro tablero Kanban (por ejemplo, "Crear el menú de navegación"), vas a repetir estos 3 pasos:

Paso A: Preparar los archivos (El carrito de compras)

git add . (Ojo con el punto al final)

¿Para qué sirve? El punto significa "todo". Le dice a Git: "Mete todos los archivos que modifiqué hoy al carrito de compras para guardarlos". Si solo quieres agregar un archivo específico, escribes su nombre: git add index.php.

Paso B: Guardar el cambio (Tomar la foto)

git commit -m "Aquí va tu mensaje"

¿Para qué sirve? Es el equivalente a darle a "Guardar partida". El -m significa mensaje.

Regla de oro: El mensaje debe ser claro y describir qué hiciste.

❌ Mal: git commit -m "cambios random"

✅ Bien: git commit -m "Agrega el formulario de contacto al HTML"

Paso C: Subir a la Nube (Compartir con el equipo)

git push

¿Para qué sirve? Toma todos los commits (fotos) que tomaste en tu computadora y los envía a GitHub para que los demás puedan ver tu código.

4. Sincronizarte con tu equipo 🔄
git pull

¿Para qué sirve? Descarga los últimos cambios que tus compañeros subieron a GitHub y los mezcla con tu código. Tip: Siempre haz un git pull antes de empezar a trabajar en la mañana, para asegurarte de tener la versión más reciente del proyecto.

🚨 ¿Qué hago si me sale un error raro?
Respira. Todos rompemos Git alguna vez.

Lee el mensaje que te da la terminal (casi siempre te sugiere el comando para arreglarlo).

Escribe git status para ver dónde estás parado.

Si el error menciona algo de "Merge Conflict", avísale a tu equipo o al instructor. Significa que dos personas editaron la misma línea de código al mismo tiempo y hay que elegir qué versión se queda.

[Comandos](https://github.com/user-attachments/assets/b6d62ff4-c085-4419-8477-d283ef17c41f)

[Verificar si mi consola en Git funciona](https://github.com/user-attachments/assets/750153c1-045c-4e5b-bc31-9185c06752fa)