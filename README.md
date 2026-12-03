<h1 align="center">José Burguillos</h1>

<p align="center">
  <strong>Desarrollador Full-Stack junior · Python · Angular · Node.js · IA: agentes, RAG y automatización</strong>
</p>

<p align="center">
  <a href="https://joseburguillos.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/jos%C3%A9-burguillos-88834932a/">LinkedIn</a> ·
  <a href="mailto:joseab078@gmail.com">Email</a>
</p>

<p align="center">
  📍 Córdoba · Disponible en toda España · Coche propio · Incorporación inmediata
</p>

## Sobre mí

Desarrollador junior al que le gusta construir cosas que **se usan de verdad**: aplicaciones web completas y, sobre todo, **soluciones con IA que le ahorran trabajo a un negocio**. Me gusta entender qué necesita el cliente antes de ponerme a programar.

Tengo el **CFGS en Desarrollo de Aplicaciones Web** (bilingüe, FP Dual en Deuser, Grupo Indra) y el **CFGM en Sistemas Microinformáticos y Redes**. Trabajo con **Angular, React y Node.js** en la web, y con **Python** en la parte de IA: **agentes y sistemas multiagente con LangGraph**, **RAG y búsqueda semántica**, automatizaciones con **n8n** y modelos locales con **Ollama**.

Ahora trabajo como **freelance para pequeños negocios**. Uno de ellos, una empresa de reformas, usa **a diario** el asistente por WhatsApp y el panel de gestión que le desarrollé.

### Cómo trabajo con IA
- **"El prompt pide, el código asegura":** la IA entiende lo que pide el usuario, pero las reglas de negocio (stock, permisos, límites) están en código y **probadas con tests**.
- **Nada de inventar:** si no encuentra la información, el asistente lo dice en lugar de improvisar una respuesta.
- **Mirar dentro, no adivinar:** registro qué herramientas usa el modelo en cada paso para detectar cuándo dice que ha hecho algo que no ha hecho.

## Proyectos destacados

**[🧸 Asistente de campaña para jugueterías](https://github.com/JoseBurguillos/Asistente_Jugueteria)** · 2026 · **nuevo**
Atiende a los clientes de una juguetería en Navidad: consulta el stock real, **recomienda regalos por gustos, edad y presupuesto** con búsqueda semántica, aparta juguetes 48 h y responde dudas de horarios o devoluciones con RAG. Las reglas (stock, límite por cliente, caducidad, solo tus reservas) están en código con **25 tests**, y el cliente se identifica por el programa, no por la IA. En el README cuento cómo detecté y arreglé que el modelo **fingía reservas**.
`Python` `LangGraph` `Tool calling` `Embeddings` `ChromaDB` `RAG` `SQLite` `Gemini` `Ollama` `pytest`

**[🎩 Orquestador multiagente: asistente interno para empleados](https://github.com/JoseBurguillos/Primer_Orquestador)** · 2026
Un agente orquestador decide qué especialistas consultar (normativa con RAG, RRHH y tickets sobre SQLite), reparte la pregunta y junta las respuestas. Confirmación antes de actuar (*human in the loop*), validaciones en el código y modelo híbrido: Gemini para el orquestador y especialistas en local con Ollama. Web en Angular, API en FastAPI y Docker Compose.
`Python` `LangGraph` `FastAPI` `Angular` `Docker` `ChromaDB` `SQLite` `Gemini` `Ollama` `pytest`

**[🏠 Asistente con IA para una empresa de reformas](https://github.com/JoseBurguillos/Asistente-empresa-de-reformas)** · 2026 · **en uso real**
Atiende las solicitudes de los clientes por WhatsApp Cloud API con un flujo de n8n de más de 50 nodos, valida los datos, los guarda en Google Drive y genera bocetos con FLUX. Panel de administración en Angular con JWT para solicitudes, visitas y presupuestos.
`n8n` `Node.js` `Express` `Angular` `SQLite` `JWT` `WhatsApp Cloud API` `FLUX`

**[🔁 RAG autocorrectivo con LangGraph](https://github.com/JoseBurguillos/rag-autocorrectivo-langgraph)** · 2026
Asistente de preguntas sobre documentos técnicos: reescribe la consulta, busca en ChromaDB y un LLM juez descarta los fragmentos irrelevantes; si no queda ninguno, dice que no lo sabe en lugar de inventar. 100 % local con Ollama y comparativa de modelos.
`Python` `LangGraph` `LangChain` `ChromaDB` `Ollama` `Pydantic`

**[💬 Chatbot de atención al cliente con RAG y memoria](https://github.com/JoseBurguillos/Rag_memoria)** · 2026
Responde solo con los documentos internos de una empresa ficticia de fibra, dice cuándo no sabe la respuesta y recuerda la conversación para entender preguntas encadenadas. Se usa desde terminal, como API REST (FastAPI) o con una web de chat (Streamlit), todo en local.
`Python` `LangGraph` `ChromaDB` `FastAPI` `Streamlit` `Ollama`

**[🍽️ Agente de reservas para un restaurante](https://github.com/JoseBurguillos/Agente-reservas-restaurante)** · 2026
Agente ReAct que consulta, crea y cancela reservas en lenguaje natural: tool calling, memoria, confirmación antes de actuar y SQLite con consultas parametrizadas.
`Python` `LangGraph` `SQLite` `Ollama`

**[⏱️ Programa de fichaje para empleados](https://github.com/JoseBurguillos/ProgramaFichajeEmpresa)** · 2026
Fichaje de entrada y salida para una empresa real: login con PIN, ubicación GPS y panel de administración.
`Python` `SQLite` `Angular`

**[🐾 ADOPT-ME](https://github.com/JoseBurguillos/TFG-adoptme)** · Proyecto de fin de grado, 2026
Plataforma de adopción con catálogo, solicitudes, favoritos, mensajería, panel de administración y pagos con Stripe.
`Angular` `TypeScript` `Node.js` `Express` `MongoDB` `JWT` `Cloudinary` `Stripe`

## Stack

| Área | Tecnologías |
| --- | --- |
| IA y LLM | Agentes y sistemas multiagente, tool calling, RAG, búsqueda semántica con embeddings, LangChain, LangGraph, ChromaDB, MCP, Ollama, Gemini, Pydantic, n8n |
| Frontend | Angular, React, TypeScript, JavaScript, HTML5, CSS3 |
| Backend y APIs | Python, FastAPI, Node.js, Express, APIs REST, JWT, C# (nociones) |
| Bases de datos | SQL, PostgreSQL, MySQL, SQLite, MongoDB |
| Datos y ML | NumPy, pandas, scikit-learn, fundamentos de machine learning |
| Herramientas y cloud | Git, GitHub, Docker, Docker Compose, Linux, Postman, Vercel, Cloudflare Workers, pytest |
| Sistemas y redes | Windows, Windows Server, Active Directory, Microsoft 365, redes LAN/Wi-Fi |

## Experiencia

- **Desarrollador freelance** · Proyectos para pequeños negocios · 09/2026 – actualidad
  Asistentes con IA y automatización de procesos conectados con otras herramientas por API, y aplicaciones web y de gestión de citas con Angular y Node.js. Entre ellos, el asistente por WhatsApp y el panel de una empresa de reformas, en uso diario.
- **Desarrollador web full stack (FP Dual)** · Deuser, Grupo Indra · 2025–2026 (4 meses)
  Funcionalidades con Angular, React y Node.js, endpoints de API REST, MongoDB, Git y Docker; nociones de C#.
- **Técnico de soporte informático (prácticas FP)** · Recosur · marzo–junio 2024
  Incidencias de hardware y software, redes básicas, Active Directory y atención al público.

## Formación

- CFGS Desarrollo de Aplicaciones Web (bilingüe, FP Dual) · IES Trassierra, Córdoba · 2024–2026
- CFGM Sistemas Microinformáticos y Redes · IES Marqués de Comares, Lucena · 2022–2024

**Idiomas:** español nativo · inglés B1 · francés A2
