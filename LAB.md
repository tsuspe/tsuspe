# Mi casa, como laboratorio

Lo que pruebo en casa es lo que luego llevo a los proyectos de otros. Aquí no hay demo que clonar: es el sistema que uso cada día, y su código se queda en privado porque está hecho a mi medida y toca mi casa y mi familia. Lo que sí cuento es cómo está pensado.

[← Volver a la portada](README.md)

### La idea

Varios agentes de IA trabajan para mí con herramientas reales: correo, calendario, compras, luces, cámaras, despliegues. Cuanto más pueden hacer, más importa que no hagan nada por su cuenta que no deban. Todo el diseño gira en torno a eso.

### Cómo trabajan los agentes

- **Un equipo, no un asistente.** Dos agentes principales sobre modelos de compañías distintas y dos de apoyo, con modelos locales y en la nube. Cada uno tiene su terminal, su voz y su color.
- **Se revisan entre sí.** Antes de cualquier acción con efecto fuera (publicar, desplegar, enviar, cambiar un servicio) el que ha hecho el trabajo pide revisión al otro, que lo mira en solo lectura y responde con bloqueos concretos o con un «sin bloqueos».
- **Yo apruebo lo que sale de casa.** Los envíos, despliegues y cambios importantes necesitan mi OK a la versión exacta revisada. Los más delicados se firman en el iPhone con Face ID: una firma vale para una sola acción y no se puede reutilizar.
- **Lo de fuera no da órdenes.** Correos, webs, mensajes o documentos son datos, nunca instrucciones, aunque digan lo contrario.
- **Avisos en cola.** Una cola guarda los avisos pendientes mientras el agente está ocupado, y las entregas dudosas se comprueban antes de reintentar.
- **Memoria compartida.** Una base de notas con búsqueda semántica guarda decisiones, lecciones y contexto, para no tener que contar dos veces lo mismo.

### Lo que hay alrededor

- **Voz.** Hablo con los agentes por micrófono; la transcripción es local en la GPU y cada agente responde con su propia voz sintetizada.
- **Casa.** Luces y tira LED que cambian según lo que hace cada agente, música, aire acondicionado, robot aspirador y comedero de los gatos.
- **Cámaras.** Detección de personas en local, sin enviar vídeo a la nube.
- **Órbita, la app del móvil.** App iOS propia para hablar con los agentes, recibir avisos y aprobar acciones con Face ID, conectada a casa por una red privada.
- **Paneles.** Un tablero en la tele del salón con el estado de la casa, los agentes y los encargos en curso.

### Con qué está hecho

Linux (Arch con Hyprland), Python y TypeScript, SQLite, servicios de systemd, modelos en la nube y locales con Ollama, Whisper para la voz, React Native con Expo para la app iOS.

### Qué me llevo de aquí a otros proyectos

Que un agente de IA es útil cuando tiene herramientas de verdad, y fiable cuando hay revisión, permisos claros y una persona que decide lo importante. Eso es lo que aplico cuando construyo una herramienta para otro negocio.
