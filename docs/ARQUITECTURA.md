# Arquitectura

## Datos por foto (`files/ai.json`)

| Clave | Qué es |
|---|---|
| `f` | número de caras |
| `t` | texto leído (OCR) |
| `L` / `l` | etiquetas de ML Kit |
| `h` | tamaño + MD5 de los primeros 64 KB (candidato a copia) |
| `H` | MD5 del archivo completo (confirma la copia) |
| `qb`, `qm`, `qd`, `qo` | nitidez (varianza del Laplaciano), brillo medio, % oscuro, % quemado |
| `fe` | caras ya convertidas a vectores |
| `x` | intentos fallidos |

Otros archivos en la carpeta privada:

- `vec.bin`: vectores de EmbeddingGemma (256 dimensiones).
- `faces.bin`: cajas y vectores de cara (192 dimensiones).
- `pets.bin`: recortes de perros y gatos (MediaPipe) convertidos a vectores de EmbeddingGemma.
- `dhash.txt`: hash perceptual para similares.
- `doctext.json`: texto de los documentos.

## Trabajos

`Jobs` tiene cuatro trabajos con cola, pausa y rehacer. Corren en `IndexService` (servicio en primer plano con wakelock):

1. **Analizar**: ML Kit, hashes, calidad y dHash en una sola lectura de la imagen.
2. **Personas**: caras (ML Kit) a vectores (MobileFaceNet).
3. **Entender**: vector de EmbeddingGemma de cada foto y de un fotograma de cada video.
4. **Mascotas**: MediaPipe (EfficientDet-Lite0) busca perros y gatos; cada recorte pasa por EmbeddingGemma.

Cuando la cola termina, `Auto` reúne lo que harían las reglas y pide tu visto bueno (se puede apagar), y calcula los hallazgos nuevos: ojos cerrados, cadenas, capturas que caducan, ráfagas, videos pesados, sugerencias para la bóveda y referentes de diseño.

## Búsqueda (`Find`)

Se juntan las coincidencias exactas (texto, etiquetas, chat, nombre) y las semánticas. Una foto semántica pasa solo si:

- supera un corte relativo al mejor resultado y a la distribución (media + k·desviación),
- y se parece a la consulta claramente más que a «una foto cualquiera».

Esa referencia evita traer resultados cuando no hay nada que buscar.

## Personas (`Faces`)

Agrupamiento ávido por coseno ≥ 0.62. Los grupos con nombre van primero. «Son la misma persona» guarda el promedio de los grupos con un nombre. «No es X» excluye esas fotos de X.

## Papelera (`Bin`)

Los archivos se mueven a `/LumaFiltro/.papelera`. Primero se anotan en `index.json` (escrito aparte y cambiado de una vez) y luego se mueven. Si un archivo está en la carpeta pero no en la lista, vuelve a la lista con 30 días completos.

## Copia de seguridad (`Backup`, `Box`, `Keys`)

- `Box`: PBKDF2-HMAC-SHA256 (310.000 vueltas) y AES-256-GCM en trozos de 1 MB. Cada trozo lleva su número y si es el último, así que se nota si el archivo se cortó o se cambió.
- Dentro va un zip: `manifest.json`, `prefs.json`, `ids.tsv` (número de cada foto → nombre y tamaño), `files/` y `vault/`.
- `Keys`: en otro celular Android da otros números a las fotos; se buscan por nombre y tamaño y se reescribe todo. Los ejemplos de personas y mascotas se conservan aunque su foto ya no esté.
- Al recuperar, primero se lee y comprueba el archivo entero y después se reemplaza. Si algo falla, vuelve lo anterior.
