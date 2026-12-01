# Programación agéntica (vibecoding)

Material abierto del curso de [JMD Learning](https://jmd-learn.online): cada sesión en orden, con su grabación, sus videos y el material de la clase.

> Programar con agentes de IA (empezando por OpenCode): instalar las herramientas, entender qué hay detrás (proveedores, modelos, parámetros, MCP, skills) y construir proyectos reales con un agente al lado.

**3 sesiones** · 2 dictadas · 2 con grabación · 2 con video resumen

## Sesiones

| # | Grupo | Fecha (hora de Lima) | Sesión | Grabación | Videos |
|---|---|---|---|---|---|
| 1 | Grupo 2 | lun 12 oct 2026, 9:40 p. m. | [Grupo 2 · Clase 1 · Instalar las herramientas y entender qué hay detrás](#g2-01) | [▶ ver](https://us06web.zoom.us/rec/share/7YkodKS8oXOTfiBcqVuUPQ3pJR-UwSbqF0rby7tXHvoht9GOsVrKzK8_shKc4IBK.61Kr0dGu-L48pKYS?pwd=DEoxflsJrDyI2eqOLgAAIAAAAFEhjlCI2zZSjKKDYJ4zLoVaElYd92kD1aRSOq7FS5YoZuFA-j-y_dYc_wDPbCD7BjAwMDAwNA) | 1 |
| 2 | Grupo 2 | fecha por confirmar | [Grupo 2 · Clase 2 · Construir un asistente con skills, plan de trabajo y Edge AI](#g2-02) | próxima | — |
| 3 | Grupo 2 | sáb 17 oct 2026, 9:45 p. m. | [Grupo 2 · Clase 3 · Tu chatbot de WhatsApp: wireframe, prototipo, Lit, Bun + Elysia, PostgreSQL y pruebas](#g2-03) | [▶ ver](https://us06web.zoom.us/rec/share/Yp2aUlzb0q7F2jgJ-yoj0VxTj7TDmBFcPsdMXIahNepBMS843oWQ1GFynmF_WCEu.HASCL6MRvcAuCKFk?pwd=DO-btE3qr3m8XY6V2wAAIAAAAKFqiQVSSYI1jGwdPAKITmwu0neplikocBeSnMmSHje3TTCOOLAriaHUJ8smEvC9TjAwMDAwNA) | 1 |

<a id="g2-01"></a>
### Grupo 2 · Grupo 2 · Clase 1 · Instalar las herramientas y entender qué hay detrás

**lun 12 oct 2026, 9:40 p. m.** · 110 min · guía: [programacion-agentica-g2/lessons/01-instalacion-y-conceptos.md](programacion-agentica-g2/lessons/01-instalacion-y-conceptos.md)

Lo que aprendes:
- Instalar y comprobar VS Code, Docker y OpenCode en tu máquina
- Explicar qué es un agente de IA y qué son un proveedor, un modelo y sus parámetros
- Conocer reglas, ahorro de contexto, MCP y las skills, y escribir tu primera skill

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/7YkodKS8oXOTfiBcqVuUPQ3pJR-UwSbqF0rby7tXHvoht9GOsVrKzK8_shKc4IBK.61Kr0dGu-L48pKYS?pwd=DEoxflsJrDyI2eqOLgAAIAAAAFEhjlCI2zZSjKKDYJ4zLoVaElYd92kD1aRSOq7FS5YoZuFA-j-y_dYc_wDPbCD7BjAwMDAwNA) · código `%+90=SSB`

🎬 **Videos:**
- [Resumen en 1 minuto](https://github.com/davrv93/curso-programacion-agentica/releases/download/videos/g2-01-resumen-1min.mp4)

📂 **Material:**
- [Instalador de todo el curso (Windows, macOS, Linux)](https://github.com/davrv93/jmd/tree/main/instalador)
- [Diapositivas de la clase 1 (PowerPoint)](programacion-agentica-g2/materials/clase-01-diapositivas.pptx)
- [Diapositivas de la clase 1 (PDF)](programacion-agentica-g2/materials/clase-01-diapositivas.pdf)
- [Repositorio del curso · davrv93/jmd (gateway de IA y este LMS)](https://github.com/davrv93/jmd)
- [skills.zip · skills del instructor (landing-editorial) para tus skills](programacion-agentica-g2/materials/skills.zip)
- [Clase 1 en PDF (objetivos, ciclo, enlaces, contenido y tarea)](programacion-agentica-g2/materials/clase-01-instalacion-y-conceptos.pdf)
- [OpenCode · documentación e instalación](https://opencode.ai/docs/)
- [OpenCode · configurar un proveedor propio (OpenAI-compatible)](https://opencode.ai/docs/providers/)
- [Descargar Visual Studio Code](https://code.visualstudio.com/download)
- [Descargar Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Docker Engine en Linux (sin Desktop)](https://docs.docker.com/engine/install/)
- [WSL en Windows (instalar Ubuntu)](https://learn.microsoft.com/windows/wsl/install)
- [OpenCode · Agent Skills (dónde van y cómo se cargan)](https://opencode.ai/docs/skills/)
- [RTK (Rust Token Killer)](https://github.com/rtk-ai/rtk)
- [caveman (skill de respuestas cortas)](https://github.com/JuliusBrussee/caveman)
- [Model Context Protocol (MCP) · especificación e introducción](https://modelcontextprotocol.io/)
- [Agent Skills · especificación](https://agentskills.io/)
- [Skills de ejemplo de Anthropic (repositorio)](https://github.com/anthropics/skills)
- [OpenRouter · modelos y capa gratuita](https://openrouter.ai/models)
- [Google AI Studio (clave de Gemini)](https://aistudio.google.com/)

🖥️ **Escenas de la clase en vivo:** [programacion-agentica-g2/live/g2-01/](programacion-agentica-g2/live/g2-01/)

<a id="g2-02"></a>
### Grupo 2 · Grupo 2 · Clase 2 · Construir un asistente con skills, plan de trabajo y Edge AI

**fecha por confirmar** · guía: [programacion-agentica-g2/lessons/02-asistente-con-skills-y-edge-ai.md](programacion-agentica-g2/lessons/02-asistente-con-skills-y-edge-ai.md)

Lo que aprendes:
- Instalar y usar los 14 skills del taller con tu modelo (OpenCode con el gateway, Claude Code u Ollama)
- Convertir un pedido vago en un plan de trabajo con tareas verificables y seguirlo en vivo con la pantalla de obra
- Correr un modelo de lenguaje, voz a texto y generación de imágenes en tu laptop y elegir el nivel que cabe en tu máquina
- Probar el asistente con usuarios reales y medir tiempos

📂 **Material:**
- [Temario del curso (3 sesiones, PDF)](programacion-agentica-g2/materials/temario-curso.pdf)
- [taller-agentico.zip · skills, herramienta obra y el asistente Tecnosito (backend + frontend)](programacion-agentica-g2/materials/taller-agentico.zip)
- [skills-taller.zip · los 14 skills, instalar.sh, AGENTS.md y prompts para Ollama](programacion-agentica-g2/materials/skills-taller.zip)
- [Plan de trabajo de Robo (plantilla para personalizar)](programacion-agentica-g2/materials/plan-robo/PLAN_TRABAJO.md)
- [Prompt para armar tu Robo desde cero (se pega a jmd)](programacion-agentica-g2/materials/plan-robo/PROMPT_ARMAR_ROBO.md)
- [Capturas de referencia: chatbot, robot, flyers, obra en vivo](programacion-agentica-g2/materials/clase-02-capturas.pdf)
- [Descargar Ollama](https://ollama.com/download)
- [Modelo qwen3 en Ollama](https://ollama.com/library/qwen3)
- [faster-whisper (voz a texto en tu máquina)](https://github.com/SYSTRAN/faster-whisper)
- [sd-turbo en Hugging Face (nivel rápida)](https://huggingface.co/stabilityai/sd-turbo)
- [sdxl-turbo en Hugging Face (nivel buena)](https://huggingface.co/stabilityai/sdxl-turbo)
- [FLUX.2 Klein 4B para mflux (nivel máxima, solo Apple Silicon)](https://huggingface.co/mflux-community/flux2-klein-4b-mflux-q4)
- [mflux (difusión con MLX en Mac)](https://github.com/filipstrand/mflux)
- [Three.js · documentación (el avatar 3D)](https://threejs.org/docs/)
- [FastAPI · documentación (el backend del asistente)](https://fastapi.tiangolo.com/)
- [Playwright · introducción (capturas y pruebas del navegador)](https://playwright.dev/docs/intro)

🖥️ **Escenas de la clase en vivo:** [programacion-agentica-g2/live/g2-02/](programacion-agentica-g2/live/g2-02/)

<a id="g2-03"></a>
### Grupo 2 · Grupo 2 · Clase 3 · Tu chatbot de WhatsApp: wireframe, prototipo, Lit, Bun + Elysia, PostgreSQL y pruebas

**sáb 17 oct 2026, 9:45 p. m.** · 150 min · guía: [programacion-agentica-g2/lessons/03-whatsapp-y-despliegue.md](programacion-agentica-g2/lessons/03-whatsapp-y-despliegue.md)

Lo que aprendes:
- Diseñar antes de programar: flujos con sus errores, wireframe en gris y prototipo navegable de la bandeja
- Vincular el número de WhatsApp de pruebas a Evolution Go con el código QR y recibir sus mensajes por webhook en tu aula
- Construir la bandeja en Lit y la API en Bun + Elysia + PostgreSQL y unirlas: el modelo responde, se refleja en la bandeja y una persona puede tomar la conversación
- Entender qué es una herramienta del agente y ver un MCP en acción
- Probar con bun test, un smoke de Playwright y un teléfono real, y medir el tiempo de respuesta (p50 y p95)

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/Yp2aUlzb0q7F2jgJ-yoj0VxTj7TDmBFcPsdMXIahNepBMS843oWQ1GFynmF_WCEu.HASCL6MRvcAuCKFk?pwd=DO-btE3qr3m8XY6V2wAAIAAAAKFqiQVSSYI1jGwdPAKITmwu0neplikocBeSnMmSHje3TTCOOLAriaHUJ8smEvC9TjAwMDAwNA) · código `^p89V2BH`

🎬 **Videos:**
- [Resumen en 1 minuto](https://github.com/davrv93/curso-programacion-agentica/releases/download/videos/g2-03-resumen-1min.mp4)

📂 **Material:**
- [★ clase-03-kit.zip · las 10 skills s3-*, el plan, el prompt, las indicaciones, fondos y el ícono del bot](programacion-agentica-g2/materials/clase-03-kit.zip)
- [Plan de trabajo del chatbot (15 tareas, para personalizar)](programacion-agentica-g2/materials/plan-chatbot/PLAN_TRABAJO.md)
- [Prompt para armar tu chatbot desde cero (se pega a jmd)](programacion-agentica-g2/materials/plan-chatbot/PROMPT_ARMAR_CHATBOT.md)
- [Indicaciones: cómo entras, qué comandos usas y qué hacer si algo falla](programacion-agentica-g2/materials/plan-chatbot/INDICACIONES.md)
- [Temario del curso (PDF)](programacion-agentica-g2/materials/temario-curso.pdf)
- [Capturas de referencia: bandeja de WhatsApp y landing](programacion-agentica-g2/materials/clase-03-capturas.pdf)
- [Maqueta de la bandeja (HTML, ábrela en el navegador)](programacion-agentica-g2/materials/sesion3-bandeja-maqueta.html)
- [Lit · documentación (componentes web sin build)](https://lit.dev/docs/)
- [Elysia · documentación (servidor web para Bun)](https://elysiajs.com/)
- [Bun · SQL (cliente de PostgreSQL incluido)](https://bun.sh/docs/api/sql)
- [Evolution Go · repositorio de la clase](https://github.com/davrv93/evolution-go)
- [Playwright · documentación](https://playwright.dev/docs/intro)
- [Excalidraw (bocetos a mano)](https://excalidraw.com/)
- [WCAG 2.2 · referencia rápida](https://www.w3.org/WAI/WCAG22/quickref/)
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [Para tu casa · taller-agentico.zip (backend del asistente y maquetas de la versión con Docker)](programacion-agentica-g2/materials/taller-agentico.zip)
- [Para tu casa · Docker Compose · documentación](https://docs.docker.com/compose/)

🖥️ **Escenas de la clase en vivo:** [programacion-agentica-g2/live/g2-03/](programacion-agentica-g2/live/g2-03/)

## Repositorios que usa el curso

- [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)
- [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [anthropics/skills](https://github.com/anthropics/skills)
- [davrv93/evolution-go](https://github.com/davrv93/evolution-go)
- [filipstrand/mflux](https://github.com/filipstrand/mflux)
- [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

## Bajar todos los videos

```bash
gh release download videos -R davrv93/curso-programacion-agentica
```

O desde la pestaña **Releases** de este repositorio.

## De dónde sale

El material de cada grupo está en su carpeta (`programacion-agentica-g2/`), copiado del LMS de JMD Learning ([davrv93/jmd](https://github.com/davrv93/jmd), commit `c0f75fd4`).
