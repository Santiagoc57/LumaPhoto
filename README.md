# Luma Photo (Luma Filtro)

App Android que revisa las fotos, videos y archivos que llegan por **WhatsApp** con **IA que corre en el teléfono**, guarda lo bueno en **Google Fotos** y manda el resto a una papelera recuperable. Ninguna foto sale del teléfono.

> Paquete `com.lumacontrol.filtro` · Android 11+ (objetivo Android 14) · Java, sin Kotlin ni Compose.

## Qué hace

| | |
|---|---|
| **Revisar** | Una por una deslizando, o todas en cuadrícula (1 a 6 columnas), con orden (recientes, antiguas, aleatorio, pesadas, relevancia), filtros con su número y selección estilo Google Fotos (mantener y arrastrar). |
| **Buscar** | Búsqueda exacta + por significado en un solo orden: texto dentro de la foto (OCR), etiquetas, chat y nombre, más embeddings de **EmbeddingGemma** para frases como «la foto del recibo del hotel». Precisión Exacta / Normal / Amplia. |
| **Analizar** | Trabajos al estilo Immich (Analizar, Personas, Entender) con pausar, solo faltantes y rehacer. Corre en un servicio en segundo plano y no repite lo ya hecho. |
| **Lo que encontré** | Duplicados exactos (hash del archivo completo), memes y cadenas, capturas, documentos, fotos borrosas, oscuras y quemadas, fotos con personas. |
| **Similares** | Casi iguales por hash perceptual (dHash) y por vectores de Gemma, con la mejor marcada. Exclusiones por búsqueda o por persona. |
| **Personas** | Detección de caras con ML Kit y vectores con **MobileFaceNet**. Agrupa, pones nombres, juntas grupos («son la misma persona») y quitas fotos («no es»). |
| **Otros archivos** | Documentos con vista previa (primera página del PDF) y búsqueda dentro del texto (PDF con OCR, Word, Excel, PowerPoint y TXT), audios y notas de voz con duración y ▶, stickers y GIF. |
| **Álbumes por chat** | Quién mandó cada foto: lee las notificaciones y, para las viejas, el chat exportado de WhatsApp. Exportación automática con un servicio de accesibilidad. |
| **Enviar** | Una o varias a WhatsApp, a Google Fotos o a cualquier app. |
| **Bóveda** | Carpeta cifrada que se abre con la huella. |

## Modelos (todo en el teléfono)

| Modelo | Uso | Tamaño |
|---|---|---|
| ML Kit: face detection, text recognition, image labeling | caras, texto (OCR) y etiquetas | incluidos en Play Services / AAR |
| EmbeddingGemma 2 (texto + imagen), LiteRT-LM | buscar y agrupar por significado | se descarga dentro de la app la primera vez |
| MobileFaceNet (TFLite) | reconocer a la misma persona | 5 MB, en `app/src/main/assets/models` |

## Compilar

Necesitas JDK 21, el SDK de Android 34 y Gradle 8.7.

```bash
gradle :app:assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

Cada push compila en **GitHub Actions** (`.github/workflows/build.yml`) y deja el APK como artefacto `LumaPhoto-APK`. Para firmar siempre con la misma clave, guarda en los secretos del repositorio `LUMA_KEYSTORE_B64` (el `.p12` en base64) y `LUMA_KEYSTORE_PASSWORD`. Sin ellos se firma con la clave de depuración. La clave **nunca** se guarda en el repositorio.

## Estructura

```
app/src/main/java/com/lumacontrol/filtro/
  MainActivity       inicio (tarjeta principal, acceso rápido, lo que encontré, por mes)
  AllActivity        vista única: cuadrícula, filtros, búsqueda, selección, papelera
  ReviewActivity     una por una
  AnalyzeActivity    trabajos y hallazgos
  Jobs, IndexService motor de trabajos en segundo plano
  Ai                 ML Kit, calidad, hashes, clasificación
  Meaning, Find      EmbeddingGemma y búsqueda mixta
  Similar, Faces     casi iguales y personas
  OtherActivity, DocText  documentos y audios
  Media, Bin, Vault  acceso a archivos, papelera y bóveda
```

Más detalle en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## Permisos

- **Acceso a todos los archivos**: leer la carpeta de WhatsApp.
- **Notificaciones**: saber de qué chat viene cada foto.
- **Accesibilidad** (opcional): exportar los chats de WhatsApp de forma automática.
- **Huella**: abrir la bóveda.

## Privacidad

No hay servidores ni cuentas. Las fotos, los vectores, las caras y los nombres se guardan solo en la carpeta privada de la app. La única descarga es el modelo EmbeddingGemma.

## Créditos

Ver [THIRD_PARTY.md](THIRD_PARTY.md). Licencia del código: [MIT](LICENSE).
