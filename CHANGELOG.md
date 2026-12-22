# Cambios

## 2.0 · 2026-12-22
- La app ahora se llama Luma Clean. Es la misma: datos y papelera siguen igual.
- Otros archivos (documentos, audios, notas de voz, stickers, GIFs y descargas) está en la pantalla principal.
- En «Una por una» los videos se reproducen dentro de la tarjeta.
- Las listas conservan su posición y «Una por una» retoma donde la dejaste.
- La papelera marca con «✓ Copia» las fotos que siguen en «WhatsApp guardadas» y pregunta antes de borrar para siempre.
- Filtros nuevos: «Ver solo» o «Esconder», con una frase que dice qué se está viendo.

## 1.5 · 2026-12-22
- Los archivos también se revisan uno por uno: ← a la papelera, → conservar, ↑ después. Recuerda lo que conservaste.

## 1.4 · 2026-12-22
- Al deslizar, la foto se inclina y muestra ✓ o ✕ antes de soltarla.
- Una esfera gira mientras analiza.

## 1.3 · 2026-12-22
- Aviso cuando hay versión nueva: una vez al día mira las publicaciones de LumaBright en GitHub, sin mandar datos. También en Ayuda › Buscar versión nueva.

## 1.2.1 · 2026-12-21
- Al abrir ya no carga el modelo de IA: usa unos 500 MB menos de memoria. Se carga al buscar o analizar y se descarga solo un minuto después.
- La app pesa la mitad: solo trae las piezas para teléfonos de 64 bits (arm64).
- En «Una por una», la foto siguiente espera detrás de la tarjeta.

## 1.2 · 2026-12-21
- Bienvenida animada la primera vez, pantalla de Ayuda con privacidad e invitar a alguien, y «Borrar todo».
- La accesibilidad queda encendida solo mientras exporta los chats de WhatsApp.

## 1.1.1 · 2026-12-20
- Corregido: el aviso «entendiendo fotos» se quedaba pegado al 100 % después de leer las fotos nuevas mientras el celular cargaba. Ahora se quita solo.

## 1.1 · 2026-12-18
- Copia de seguridad cifrada con contraseña (AES-256-GCM), con la bóveda si quieres. Se recupera también en otro celular.
- Aviso cuando algo de la bóveda no tiene copia, y confirmación antes de borrarlo.
- Limpieza rápida por montones, con los que se parecen a lo que ya borraste primero.
- Buscar parecidas desde una o varias fotos, y «Elegir hasta aquí».
- Las reglas preguntan antes de mover algo y dejan un historial. Un original solo sale de WhatsApp si su copia está completa.
- Búsquedas sugeridas con cantidad; excluir con «gatos sin carro»; filtros con «Solo» y «Sin».
- Otros archivos con búsqueda, filtros por tipo, vistas, papelera y copias exactas.
- Similares con parecido y tiempo ajustables, y «Hasta aquí».
- También revisa lo que enviaste por WhatsApp.
- Corregido: si la app se cerraba mientras movía archivos a la papelera, podían quedar ocultos en ella. Ahora vuelven a aparecer.
- Corregido: enviar fotos de chats ocultos cerraba la app.
- Pruebas automáticas de papelera, reglas, copias y copia de seguridad.

## 2026-12-17
- Buscar y Todas son una sola vista («Buscar»), que entiende personas, mascotas, chats, videos y fechas y aprende de «sí era / no era».
- Mascotas dentro de Personas: MediaPipe recorta perros y gatos y Gemma los reconoce por nombre.
- «Buscar más»: candidatos de una persona o mascota para confirmar sí / no / no sé.
- Nuevos hallazgos: ojos cerrados, cadenas y saludos, capturas que caducan, documentos importantes, ráfagas, videos pesados, para la bóveda y referentes de diseño.
- Reglas automáticas y limpieza semanal; comprimir videos.
- Visor con barras de íconos, deslizar entre fotos, fondo de pantalla y abrir en la galería.
- Un solo menú Enviar: carpeta en el celular, WhatsApp, Google Fotos, Drive, OneDrive y todas las apps.
- Quitado «Calidad alta» (el modelo no admite más de 70 tokens por imagen).
- README en inglés con versión en español.

## 2026-12-16
- Encabezado con contador junto al título y botones: tamaño (tocar cambia, mantener despliega), Elegir (1 toque elegir, 2 todas, 3 salir), precisión, una por una y enviar.
- Buscar usa la misma vista que todo lo demás: filtros, orden, chats y selección.
- Chats en una lista desplegable con casillas y buscador.
- Búsqueda más precisa: cada foto se compara contra «una foto cualquiera».
- Entender también lee videos (un fotograma).
- Similares: excluir grupos por búsqueda o por persona.
- Personas: juntar grupos («son la misma persona») y quitar fotos («no es»).
- Documentos con vista previa y búsqueda dentro del texto; audios con duración.
- Copias exactas confirmadas con el hash del archivo completo.
- «Lo que encontré» en el inicio.
- Personas con MobileFaceNet.
- Vista única (cuadrícula / una por una), selección arrastrando, precisión de búsqueda, similares con Gemma.

## 2026-12-15
- Analizar estilo Immich con trabajos, calidad (borrosas, oscuras, quemadas), en vivo, hallazgos y recomendaciones.
- Inicio estilo PhotoClean con la fuente Bricolage Grotesque.
- Búsqueda por significado en el teléfono con EmbeddingGemma 2. Se quitó OpenAI: nada sale del teléfono.
- Exportación automática de chats que salta los que WhatsApp no puede exportar.

## 2026-12-14
- Primera versión: revisar fotos de WhatsApp con IA en el teléfono y guardarlas en Google Fotos.
- Álbumes por chat, papelera propia, similares, por mes, bóveda con huella, buscar dentro de las fotos, otros archivos, comprimir videos y criterios editables.
