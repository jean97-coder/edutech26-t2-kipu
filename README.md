# KIPU — Asistente educativo sin internet
**Track T2 · Infraestructura educativa y conectividad offline**

🎒 KIPU — Asistente Educativo 100 % Offline con n8n e IA Local
Tracks: T1 (Brecha de acceso · Tutor adaptativo) · T2 (Infraestructura educativa · Conectividad offline)
 Criterio C4: Automatización e inteligencia local con flujos exportados en /n8n.
Un servidor escolar de bolsillo: una sola computadora modesta del aula funciona como plataforma educativa autónoma, con IA local (Ollama) y flujos automatizados en n8n, sin internet y sin nube. Está pensado para las escuelas rurales multigrado del Ecuador.

📌 Tabla de contenidos
El problema
Usuarios del proyecto
Arquitectura
Fuentes

1. El problema
Las soluciones EdTech tradicionales dan por hecho internet estable y un dispositivo por estudiante. En la ruralidad ecuatoriana esa premisa no se cumple:
Indicador
Realidad rural (Ecuador)
Qué implica para el diseño
Escuelas UBP (unidocentes, bidocentes, pluridocentes)
6.733 planteles (54 % de las escuelas públicas), con 182.071 estudiantes y solo 10.606 docentes.
Un docente enseña a varios grados a la vez y necesita herramientas que multipliquen su tiempo.
Conectividad escolar
Solo 27 % de las instituciones rurales tiene internet efectivo (frente al 83 % urbano).
El sistema debe funcionar 100 % offline. Depender de APIs en la nube lo vuelve inviable.
Computadoras en casa
Solo 16,2 % de los hogares rurales tiene computadora o tablet.
El aprendizaje asistido tiene que ocurrir en la escuela, no en casa.
Equipamiento en el aula
Lo habitual es 1 PC del docente o laboratorios de ~6 PCs para más de 20 estudiantes.
Debe correr en hardware limitado (solo CPU, 8 GB de RAM) y servir tanto con 1 PC como en red local.

El cuello de botella real
El problema va más allá de la fibra óptica. El 80 % de los docentes rurales reporta que la falta de conectividad y de dispositivos limita su trabajo diario, y además atiende aulas multigrado con herramientas que no fueron diseñadas para su realidad.
Pregunta que guía el proyecto: ¿Cómo damos a un docente rural, con una sola computadora y sin internet, un asistente que prepare material para varios grados a la vez y guíe a sus estudiantes con base en los textos oficiales del MINEDUC?

2. Usuarios del proyecto
👩‍🏫 Usuario principal: docente rural multigrado




Contexto
Escuela uni, bi o pluridocente. Atiende varios grados en la misma aula. Tiene 1 laptop o PC y no hay internet, o es intermitente.
Dolores
Poco tiempo para planificar para varios grados. Faltan materiales adaptados. No puede usar herramientas en línea.
Lo que obtiene
En un clic, fichas de ejercicios con solucionario para varios grados sobre el mismo tema, listas para imprimir o copiar en el pizarrón, además de un reporte de los temas donde sus estudiantes tienen más dificultad.
Nivel técnico esperado
Básico: copiar un PDF a una carpeta y llenar un formulario web.

🧒 Usuario secundario: estudiante de escuela rural




Contexto
Estudiante de EGB. Usa la PC del aula, una tablet o un celular viejo conectado a la red local de la escuela.
Dolores
Mientras el docente atiende a otro grado, se queda sin acompañamiento. En casa no tiene computadora ni internet.
Lo que obtiene
Un tutor que lo guía paso a paso según su grado, que responde solo con los libros oficiales y cita la página de donde sale cada respuesta.
Consideración
En los primeros grados la lectura todavía está en desarrollo, así que la interfaz debe ser simple, con iconos grandes y voz como mejora futura.

🏫 Usuarios indirectos
Usuario
Beneficio
Directivos / asesores educativos
Reciben reportes de progreso agregados y anonimizados cuando la laptop se conecta a internet.
Familias
Sus hijos reciben refuerzo en la escuela sin gastar datos móviles ni necesitar una computadora en casa.

3. Arquitectura
Principios de diseño
Offline primero: todo funciona sin internet. La conexión solo se usa para sincronizar, cuando hay.
Hardware modesto: solo CPU y 8 GB de RAM, con modelos cuantizados (Q4_K_M).
Una PC basta: si hay más dispositivos, se conectan por Wi-Fi local. Si no, todo corre en la PC del docente.
Respuestas ancladas al currículo: RAG local sobre los textos oficiales del MINEDUC.
Privacidad de menores: los datos se quedan en el aula y solo salen reportes agregados.
Vista general
💻 Servidor escolar de bolsillo (1 laptop / mini-PC)🏫 Aula rural (sin internet)sincronización diferida(reportes anonimizados)👩‍🏫 Docente(PC del aula)🧒 Estudiantes(tablets / celulares / PCs)📶 Wi-Fi local(router o hotspot, sininternet)🌐 Interfaz web ligera(PWA)⚙️ n8n self-hosted(webhooks protegidos ·editor solo en localhost)🧠 OllamaLLM local + embeddings🗂️ Base vectorial(Qdrant / sqlite-vec)🗄️ SQLiteprogreso y dificultades🖨️ Generador de PDF(Gotenberg)📁 Carpeta de libros(PDFs MINEDUC)☁️ Servidor central / asesor(solo cuando hay señal)
Flujos de n8n
Los tres flujos están exportados en JSON dentro de /n8n.
Flujo 3 · Sincronización diferidaNoSíRevisiónprogramada¿Hayinternet?GuardarlocalmenteSubir reportesagregadosDescargaractualizacionesFlujo 2 · Tutor y generador de fichasWebhook(estudiante o docente)Buscar enlos libros (RAG)LLM local(según grado)Respuesta guiada+ cita de páginaFichas multigrado+ solucionario (PDF)Registro dedificultadesFlujo 1 · Ingesta de librosNuevo PDFen la carpetaExtraer textoDividir enfragmentosEmbeddings(Ollama)Basevectorial
Flujo
Archivo
Disparador
Resultado
1. Ingesta de currículo
01-ingesta-libros-offline.json
El docente copia un PDF en la carpeta local
El libro queda indexado en la base de conocimiento, sin intervención técnica
2. Tutor y fichas
02-tutor-y-generador-fichas.json
Webhook desde la interfaz web
Estudiante: guía paso a paso con cita del libro. Docente: fichas imprimibles para varios grados
3. Sincronización
03-sincronizacion-diferida.json
Revisión programada de conectividad
Store-and-forward: sube reportes anonimizados y descarga actualizaciones cuando hay señal

Stack tecnológico
Capa
Tecnología
Por qué
Orquestación
n8n (self-hosted)
Flujos visuales, exportables y que el equipo puede mantener
IA local
Ollama · qwen3:4b / qwen3:1.7b + modelo de embeddings
Corre solo con CPU, con modelos cuantizados
Conocimiento
Qdrant o sqlite-vec
Persistente, a diferencia del vector store en memoria de n8n
Datos
SQLite
Liviano y sin servidor adicional
Documentos
Gotenberg (HTML → PDF)
Genera las fichas imprimibles sin internet
Interfaz
PWA ligera en red local
Funciona en dispositivos viejos, sin instalar nada

Seguridad en la red local
El editor de n8n solo está disponible en localhost. Los estudiantes no pueden acceder a él.
Los webhooks se protegen con autenticación (token o auth básica).
Los datos de estudiantes no salen del aula. La sincronización envía solo indicadores agregados por aula, en línea con la Ley Orgánica de Protección de Datos Personales del Ecuador.
4. Fuentes
INEC (julio 2025): ENEMDU TIC, indicadores de tecnologías de la información y comunicación. PDF oficial
MINEDUC / UNAE: modelo educativo UBP. WWF Ecuador / MINEDUC · Revista RUNAE (UNAE)
Akdemik (mayo 2025): Aulas sin Fronteras: Transformando la Educación Pública Ecuatoriana. PDF
Dialnet (junio 2025): Innovaciones Tecnológicas en la Educación Fiscal Ecuatoriana (2020–2025). PDF
Datos Abiertos MINEDUC (AMIE): registro administrativo de instituciones educativas. Portal
