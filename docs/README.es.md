# Luma Photo

Revisa fotos y videos de WhatsApp con modelos locales.

**[Cómo empezar](#compilar)** · [English](../README.md) · [Contacto](https://github.com/Santiagoc57/LumaPhoto/issues/new?title=Contacto%20%7C%20Luma%20Photo) · [![CI](https://github.com/Santiagoc57/LumaPhoto/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaPhoto/actions/workflows/build.yml)

**Primera prueba.** En Android 11 o posterior, prueba con dos copias de una imagen de prueba en los archivos de WhatsApp. Revisa el grupo de duplicados antes de mover algo a la papelera.

<img src="assets/social-preview.png" width="480" alt="Luma Photo · Android · Local analysis">

WhatsApp llena el teléfono de memes, cadenas, fotos borrosas, capturas que caducaron la semana pasada y diez copias
de la misma imagen. **Luma Photo** (dentro de la app se llama *Luma Filtro*) lo revisa todo con modelos de IA que
corren en el propio teléfono, te dice qué vale la pena y te deja limpiar cientos de archivos con pocos toques. Lo
bueno se copia a una carpeta de la galería que Google Fotos puede respaldar; el resto va a una papelera con 30 días de recuperación.

> [!NOTE]
> Paquete `com.lumacontrol.filtro` · Android 11+ de 64 bits (arm64) · objetivo Android 14 · Java, con la interfaz hecha en código.

## Funciones

| Función | Descripción |
| --- | --- |
| **Revisar** | Una por una deslizando, o todas en cuadrícula (1 a 6 columnas) con orden (recientes, antiguas, aleatorio, pesadas, relevancia), filtros con su número y selección estilo Google Fotos (mantener y arrastrar). |
| **Buscar con tus palabras** | Una sola caja: texto dentro de la foto (OCR), etiquetas, chat y nombre, más vectores de **EmbeddingGemma** para frases como *«el recibo del hotel»*. Entiende personas, mascotas, chats, videos, fechas (*«Michi en marzo»*) y exclusiones (*«gatos sin carro»*), y muestra lo que entendió. También sugiere búsquedas con cuántas fotos trae cada una. Marca resultados como correctos o no y aprende. |
| **Analizar** | Trabajos al estilo Immich (Analizar, Personas, Entender, Mascotas) con pausar, solo faltantes y rehacer. Corren en un servicio en segundo plano, no repiten lo hecho y se hacen a un lado mientras usas la app. |
| **Lo que encontré** | Duplicados exactos (hash del archivo completo), memes y cadenas, capturas, documentos, fotos borrosas, oscuras y quemadas, **ojos cerrados**, **capturas que caducan** (códigos, boletas, envíos), **ráfagas** (se queda la mejor), **videos pesados**, **sugerencias para la bóveda** y **referentes de diseño**. |
| **Reglas** | Automatizaciones simples como *«Michi → guardar copia»*. Al terminar el análisis **pregunta antes**: cuántas fotos son, cuáles marcaste tú y cuáles reconoció. Un original solo sale de WhatsApp cuando su copia está completa, y queda un historial de lo hecho. |
| **Limpieza semanal** | Una notificación cada semana con lo que puede irse, lista para revisar. |
| **Similares** | Casi iguales por hash perceptual (dHash) y por vectores de Gemma, con la mejor marcada, parecido y tiempo ajustables, y «Hasta aquí» para borrar lo que ya viste. |
| **Personas y mascotas** | Caras con ML Kit + **MobileFaceNet**: agrupar, nombrar, juntar («es la misma persona») y quitar («no es»). Perros y gatos se encuentran con **MediaPipe** y se reconocen por nombre. **Buscar más** muestra candidatos para confirmar sí / no / no sé. |
| **Visor** | Desliza entre fotos; arriba papelera / guardar / bóveda / persona, abajo fondo de pantalla, abrir en la galería y enviar. |
| **Enviar a donde sea** | Una sola lista: carpeta en el celular, WhatsApp, Google Fotos, Drive, OneDrive y cualquier otra app. Al volver pregunta qué hacer con los originales (papelera, carpeta «Enviados» o dejarlos). |
| **Otros archivos** | Documentos con vista previa y búsqueda dentro (PDF con OCR, Word, Excel, PowerPoint, TXT), filtros por tipo (PDF, Word, zip, psd, ai…), copias exactas entre carpetas, notas de voz, stickers y GIF. |
| **Álbumes por chat** | Quién mandó cada foto, por las notificaciones y, para las viejas, por los chats exportados de WhatsApp (exportación automática con un servicio de accesibilidad). |
| **Comprimir videos** | Recodifica videos pesados con Media3 para liberar espacio. |
| **Bóveda** | Carpeta cifrada que se abre con la huella, con aviso cuando algo en ella no tiene copia de seguridad. |
| **Limpieza rápida** | Montones ya armados (copias exactas, sobras de ráfagas, capturas caducadas, temas parecidos). Primero salen los que se parecen a lo que ya borraste. Una decisión por montón: borrar, guardar, ver o saltar. Los montones por tema dejan fuera a tus personas, tus mascotas y los documentos importantes. |
| **Buscar parecidas** | Elige una o varias fotos y salen las más cercanas, de más a menos, con precisión ajustable y «Elegir hasta aquí». |
| **Copia de seguridad cifrada** | Nombres, mascotas, reglas, lo aprendido, el análisis y, si quieres, la bóveda, en un archivo con contraseña. En otro celular reconoce tus fotos por nombre y tamaño. |
| **Bienvenida y ayuda** | Un recorrido animado la primera vez, cómo se usa, qué pasa con tus datos, pasarle la app a alguien y un botón para borrar todo. |

## Cómo funciona

```mermaid
flowchart LR
  wa["Archivos de WhatsApp<br/>fotos · videos · archivos"] --> jobs
  subgraph jobs["Trabajos en segundo plano (IndexService)"]
    a["Analizar<br/>etiquetas ML Kit · OCR · calidad · hashes"]
    p["Personas<br/>caras ML Kit → MobileFaceNet"]
    u["Entender<br/>vectores EmbeddingGemma"]
    pe["Mascotas<br/>recortes MediaPipe → Gemma"]
  end
  jobs --> store[("Carpeta privada de la app<br/>ai.json · vec.bin · faces.bin · pets.bin")]
  store --> auto["Auto<br/>hallazgos + reglas"]
  store --> find["Find<br/>exacta + significado"]
  auto --> ui["Revisar · Buscar · Personas"]
  find --> ui
  ui -->|guardar| gp["Carpeta de la galería / apps"]
  ui -->|papelera| bin["Papelera de 30 días"]
  ui -->|privado| vault["Bóveda con huella"]
```

### Modelos (todo en el teléfono)

| Modelo | Uso | Tamaño |
| --- | --- | --- |
| ML Kit: face detection, text recognition, image labeling | caras, texto (OCR) y etiquetas | incluidos en Play Services / AAR |
| EmbeddingGemma (texto + imagen), LiteRT-LM | buscar y agrupar por significado | se descarga dentro de la app la primera vez |
| MobileFaceNet (TFLite) | reconocer a la misma persona | 5 MB, en `app/src/main/assets/models` |
| EfficientDet-Lite0 (MediaPipe) | encontrar perros y gatos | 4,6 MB, en `app/src/main/assets/models` |

## Compilar

Necesitas JDK 21, el SDK de Android 34 y Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaPhoto.git
cd LumaPhoto
gradle :app:testDebugUnitTest   # papelera, reglas, copias y copia de seguridad
gradle :app:assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

Cada push compila en **GitHub Actions** (`.github/workflows/build.yml`) y deja el APK como artefacto
`LumaPhoto-APK`. Para firmar siempre con la misma clave, guarda en los secretos del repositorio `LUMA_KEYSTORE_B64`
(el `.p12` en base64) y `LUMA_KEYSTORE_PASSWORD`. Sin ellos se firma con la clave de depuración. La clave **nunca**
se guarda en el repositorio.

## Estructura

```text
app/src/main/java/com/lumacontrol/filtro/
  MainActivity        inicio (tarjeta principal, acceso rápido, lo que encontré, por mes)
  AllActivity         Buscar: cuadrícula, filtros, búsqueda, selección, papelera
  ReviewActivity      una por una
  ViewerActivity      visor a pantalla completa con deslizar
  QuickActivity       Limpieza rápida: montones ya armados
  MatchActivity       «Buscar más»: confirmar candidatos de una persona o mascota
  AnalyzeActivity     trabajos y hallazgos
  Jobs, IndexService  motor de trabajos en segundo plano
  Ai                  ML Kit, calidad, hashes, clasificación
  Meaning, Find       EmbeddingGemma y búsqueda mixta
  Similar, Faces, Pets  casi iguales, personas y mascotas
  Auto                hallazgos inteligentes, reglas y limpieza semanal
  OtherActivity, DocText  documentos y audios
  Media, Bin, Vault   acceso a archivos, papelera y bóveda
  Backup, Box, Keys   copia de seguridad, formato del archivo, reconocer las fotos en otro celular
  WelcomeActivity, HelpActivity  bienvenida, ayuda y compartir
```

Más detalle en [ARQUITECTURA.md](ARQUITECTURA.md).

## Permisos

- **Acceso a todos los archivos:** leer la carpeta de WhatsApp.
- **Notificaciones:** saber de qué chat viene cada foto.
- **Accesibilidad** (opcional): exportar los chats de WhatsApp de forma automática. Se apaga sola al terminar.
- **Huella:** abrir la bóveda.

## Antes de confiarle tus fotos

- **Google Fotos no sube nada por sí solo.** La app copia en `Pictures/WhatsApp guardadas`; activa esa carpeta en Google Fotos ›
  Ajustes › Copia de seguridad › Carpetas del dispositivo.
- **La bóveda vive solo en este celular.** Si desinstalas la app, borras sus datos o quitas el bloqueo de pantalla, se pierde. Haz
  una copia que la incluya y guárdala en otro lado.
- **La contraseña de la copia no se puede recuperar**, y las fotos fuera de la bóveda no van en la copia.

## Privacidad

No hay servidores ni cuentas. Las fotos, los vectores, las caras y los nombres se guardan solo en la carpeta privada
de la app. La única descarga es el modelo EmbeddingGemma. Este README no tiene capturas a propósito: la app muestra
tus propias fotos.

## Créditos

Ver [THIRD_PARTY.md](../THIRD_PARTY.md). Licencia del código: [MIT](../LICENSE).

## Contacto y colaboración

¿Te interesa Luma Photo o quieres colaborar? [No dudes en contactarme por GitHub](https://github.com/Santiagoc57/LumaPhoto/issues/new?title=Contacto%20%7C%20Luma%20Photo).

[Reporta un error](https://github.com/Santiagoc57/LumaPhoto/issues/new?template=bug.md) o [propón una mejora](https://github.com/Santiagoc57/LumaPhoto/issues/new?template=feature.md). Para empezar, prueba la guía y envía una corrección con el paso que te generó dudas.

Los reportes son públicos. Omite datos personales y credenciales. Si te resultó útil, puedes dejar una estrella o [ver mis otros proyectos](https://github.com/Santiagoc57?tab=repositories).
