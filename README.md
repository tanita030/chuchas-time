# chucha's time 🐚

Web app marina para Iahn, Dani, Raúl, Pablo, Patricia y Aitana, hecha con HTML, CSS y JavaScript para móviles. Cada persona elige quién quiere ayudar (idealmente, un animalito que se le parezca), responde tres preguntas para conocerlo y resuelve un criptograma para encontrar su medicina. Al salvarlo, recibe una pecera para decorar. El calendario compartido queda disponible para consultar coincidencias de disponibilidad y organizar una quedadita si apetece.

## Publicarla en GitHub Pages

1. Crea un repositorio en GitHub y sube `index.html`, `README.md`, `firebase-config.js`, `firestore.rules` y la carpeta completa `assets/` a la raíz.
2. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`.
3. Comparte con el grupo el enlace HTTPS que GitHub Pages muestra ahí.

## Activar sincronización automática con Firebase

La app sincroniza automáticamente perfiles, peceras y disponibilidad con Firebase. `firebase-config.js` ya contiene la configuración web del proyecto; no hace falta crear un servidor aparte. Si conectas otro proyecto, reemplaza la configuración por los datos de su app web.

1. En Firebase Console, activa **Authentication → Sign-in method → Anonymous**.
2. En **Authentication → Settings → Authorized domains**, comprueba que esté el dominio de GitHub Pages (por ejemplo, `aitana.github.io`).
3. Crea una base de datos de **Firestore** si todavía no existe. En **Rules**, publica el contenido de `firestore.rules`.
4. Publica también `firebase-config.js` en GitHub Pages. Al abrir la app, Firebase crea una sesión anónima automáticamente; cada persona solo tiene que elegir su nombre.

Si Firebase no está disponible, la app sigue funcionando en modo local y guarda los datos en ese navegador. Al recuperar la conexión, la app vuelve a intentar sincronizar.

**Acceso compartido:** la autenticación anónima evita pedir correo, pero no identifica a cada amigo. Cualquier visitante que encuentre la web puede autenticarse anónimamente y leer o modificar los seis perfiles, peceras y disponibilidades. Comparte el enlace solo con el grupo; para restringir quién puede cambiar los datos haría falta añadir códigos de acceso u otra autenticación. La configuración web de Firebase no es un secreto, pero no publiques claves de cuenta de servicio ni archivos JSON privados.

## Cómo usarla

- Iahn, Dani, Raúl, Pablo, Patricia y Aitana eligen su perfil y qué animalito quieren curar; pueden escoger uno que se parezca a ellos.
- El botón ↻ reinicia los datos del perfil seleccionado tras confirmarlo. Elegir un nombre no verifica la identidad, así que cualquiera con acceso a la app podría reiniciar ese perfil.
- El test de tres preguntas sirve para conocer al animal; después hay que resolver el criptograma de la medicina. Una pista revela una letra al azar.
- Al completar ambas pruebas, el animalito se salva y aparece el regalo: una pecera para decorar.
- El botón **?** abre tests opcionales de otras criaturas.
- En la pecera se pueden arrastrar, girar, redimensionar y cambiar de capa los objetos; también alimentar a los peces y limpiar el agua.
- El calendario opcional permite marcar la disponibilidad de las seis personas por día y momento del día para encontrar coincidencias si quieren quedar.

Si la nube aún no está configurada, los datos se guardan en el navegador de cada móvil.
