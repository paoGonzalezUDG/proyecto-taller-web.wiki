Durante el taller, es muy probable que yo suba nuevos recursos al repositorio principal (como una nueva carpeta de imágenes, una corrección en el código o un archivo base de PHP). 

Para descargar esas novedades a tu computadora **sin borrar el progreso de tu portafolio**, sigue estos pasos exactamente en este orden:

### Paso 1: Guarda tu trabajo actual
Nunca descargues cosas nuevas si tienes archivos a medias. Asegúrate de estar en tu rama y empaca tus cambios actuales:
1. `git add .`
2. `git commit -m "Guardo mis avances antes de actualizar"`

### Paso 2: Trae la magia del repositorio principal 🪄
Ahora le diremos a Git que vaya a mi rama (`main`) y traiga los archivos nuevos para mezclarlos con los tuyos:
3. `git pull origin main`
*(Nota: Si por casualidad se abre una pantalla con texto raro en la terminal pidiendo un mensaje, no te asustes. Solo escribe `:wq` y presiona la tecla `Enter` para salir).*

### Paso 3: Sube la mezcla a tu nube ☁️
Ahora tienes tu código intacto + mis actualizaciones. Respalda esta nueva versión en tu GitHub:
4. `git push origin portafolio-TU_NOMBRE`

---

### 🚨 ¡Auxilio! Me salió un texto rojo que dice "Merge Conflict"
¡Que no cunda el pánico! Es lo más normal del mundo en una agencia. Significa que tú y yo modificamos **exactamente la misma línea del mismo archivo** y Git no quiere adivinar cuál es la correcta.

**¿Cómo se arregla en 3 clics?**
1. Abre el archivo que tiene el conflicto en Visual Studio Code.
2. Verás el código resaltado con colores llamativos (verde y azul). Justo arriba de ese bloque, VS Code te mostrará unos botones muy claros.

3. Haz clic en **"Accept Both Changes"** (Aceptar ambos cambios) si quieres conservar tu código y el mío, o elige la versión que consideres correcta.
4. Guarda el archivo con `Ctrl + S`.
5. Vuelve a hacer el Paso 1 en tu terminal (`git add .` y `git commit -m "Conflicto resuelto"`) y ¡listo! Conflicto superado como todo un profesional.