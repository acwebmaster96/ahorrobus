# Gestión de Destinos - App Web Local

Aplicación web responsive (móvil y escritorio) para consultar, crear, editar y eliminar destinos desde un archivo JSON alojado en GitHub.

## Características
- Fondo negro, barra de búsqueda blanca, botón buscar azul claro.
- Búsqueda por clave (exactamente 3 caracteres) o por nombre de destino (4+ caracteres, parcial).
- Búsqueda por marca con botones coloreados.
- Crear, editar y eliminar con confirmación.
- Colores de marcas:
  - AU SIERRA: Naranja Brillante (#FF7F00)
  - VOLCANES: Rojo Brillante (#FF0000)
  - TEXCOCO: Amarillo Brillante (#FFFF00)
  - SUR: Verde Brillante (#00FF00)
- Actualiza el JSON en GitHub mediante la API (requiere token).

## Configuración en GitHub

1. Crea un nuevo repositorio en GitHub (puede ser público o privado).
2. Sube el archivo `destinos.json` (puedes usar el de ejemplo incluido o uno vacío `[]`).
3. Ve a **Settings → Developer settings → Personal access tokens → Fine-grained tokens** (recomendado) o Tokens (classic).
   - Para classic: genera un token con el scope `repo`.
   - Para fine-grained: selecciona el repositorio y da permiso **Contents: Read and Write**.
4. Copia el token generado (no lo compartas).

## Cómo ejecutar la app localmente

1. Descarga `index.html` y colócalo en una carpeta.
2. Abre una terminal en esa carpeta y ejecuta:
   ```bash
   python3 -m http.server 8000
   ```
3. En tu computadora abre: `http://localhost:8000`
4. Para acceder desde el celular (misma red WiFi):
   - Encuentra la IP de tu computadora (`ipconfig` en Windows, `ifconfig` o `ip a` en Linux/Ubuntu).
   - En el celular abre: `http://TU-IP:8000` (ejemplo: `http://192.168.1.100:8000`)
5. En la app, ve a **Configuración GitHub** e ingresa:
   - Usuario de GitHub
   - Nombre del repositorio
   - Ruta del archivo (ejemplo: `destinos.json`)
   - Token personal
6. Guarda y la app cargará los datos automáticamente.

**Nota de seguridad:** El token se guarda solo en el navegador local (localStorage). No lo subas a ningún lugar público.

## Notas
- La clave debe ser única y de 3 caracteres.
- Después de crear/editar/eliminar se hace un commit automático al repositorio.
- Si hay conflicto (alguien más editó), recarga los datos.
- Ideal para uso personal en red local.
