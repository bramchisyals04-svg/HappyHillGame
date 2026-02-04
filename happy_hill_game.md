# Happy Hill — Juego

Resumen
-------
Happy Hill es un juego de plataformas lateral simple donde el personaje corre hacia la derecha por una colina. El objetivo es llegar lo más lejos posible y conseguir la mayor puntuación al esquivar obstáculos y recoger objetos.

Cómo jugar
----------
- Controles:
  - Saltar: evita piedras, troncos y cruza huecos cortos.
  - Agachar: evita troncos bajos.
  - Esperar: no hacer nada (a veces es la mejor opción).
- Objetos:
  - Monedas: suman puntos.
  - Corazones: dan +1 vida (máx 5).
- Obstáculos:
  - Piedra: esquivar con salto.
  - Tronco: saltar o agacharse según tipo.
  - Hueco: saltar (si es muy largo, no se puede).
- Vidas: empiezas con 3 vidas. Al perder todas, termina la partida.
- Objetivo: llegar lo más lejos posible y maximizar la puntuación.

Archivos del proyecto
---------------------
- `index.html` — página principal que carga el juego.
- `style.css` — estilos del juego/página.
- `game.js` — lógica del juego.
- `spritesheet.png` — hoja de sprites con las imágenes del juego.

Ejecutar localmente
-------------------
1. Asegúrate de que los cuatro archivos (`index.html`, `style.css`, `game.js`, `spritesheet.png`) estén en la misma carpeta.
2. Intenta abrir `index.html` directamente con el navegador (doble clic).  
   - Si todo carga, ya puedes jugar.
3. Si ves errores (recursos bloqueados o fetch/imports), usa un servidor local:
   - Con Python 3:
     - `python -m http.server 8000`
     - Abrir: `http://localhost:8000`
   - Con npx (sin instalar):
     - `npx http-server -p 8000`
4. Revisa la consola del navegador (DevTools) si algo falla: 404 para imágenes (ruta incorrecta), errores de módulo (usar `type="module"` en el script), `CORS` o recursos bloqueados.

Publicar en GitHub Pages
------------------------
1. Empuja los archivos al repo (`main` o rama `gh-pages`).
2. En GitHub → Settings → Pages, selecciona la rama y la carpeta raíz y habilita.
3. Espera unos minutos y visita: `https://<tu-usuario>.github.io/<repo>/`

Mejoras sugeridas
-----------------
- Guardado de puntuación más alta en localStorage.
- Animaciones y partículas al recoger objetos.
- Dificultad dinámica (aumenta la velocidad con el tiempo).
- Controles táctiles para móviles.

Créditos
--------
Desarrollado por el autor del repositorio `bramchisyals04-svg/HappyHillGame`.

Licencia
--------
Añade aquí la licencia que prefieras (por ejemplo MIT). Si no hay licencia en el repo, el código no está explícitamente libre para uso público.
