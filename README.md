# Support AI

Este proyecto contiene el Producto Mínimo Viable (MVP) de un asistente virtual inteligente desarrollado como Proyecto de Fin de Grado. El sistema utiliza una arquitectura RAG (Retrieval-Augmented Generation) para responder preguntas basadas en documentos específicos, garantizando respuestas veraces y privadas. La infraestructura está desplegada enteramente en Microsoft Azure.

![Diagrama de Arquitectura RAG](./arquitectura.png)

## Objetivo

El objetivo de este proyecto es demostrar la viabilidad de un sistema de IA que:

- Indexa documentos técnicos o corporativos.
- Recupera información relevante mediante búsqueda vectorial.
- Genera respuestas naturales utilizando modelos de lenguaje (LLMs) en Azure.

## Características

- Generación Aumentada por Recuperación (RAG): Consulta de documentos en tiempo real para evitar alucinaciones del modelo.
- Seguridad Enterprise: Autenticación y autorización gestionada mediante Azure Entra ID.
- Interfaz Web: Aplicación accesible desde el navegador desplegada en Azure App Service.
- Gestión de Historial: Almacenamiento de sesiones y contextos de usuario.

## Arquitectura del Sistema

El proyecto utiliza un ecosistema nativo de Azure para garantizar escalabilidad y rendimiento:
- Azure AI Foundry: Orquestación de modelos de lenguaje (LLMs) y flujos de IA.
- Azure AI Search: Motor de búsqueda vectorial para la recuperación de fragmentos relevantes.
- Azure Blob Storage: Almacenamiento de los documentos fuente (PDFs, DOCX, etc.).
- Cosmos DB: Base de datos NoSQL para el almacenamiento del historial de conversaciones.
- Azure Web App: Hosting del frontend y backend de la aplicación.
- Azure Entra ID: Gestión de identidades y acceso seguro.

## Requisitos Previos

Suscripción de Azure activa. En este caso se ha utilizado la suscripción de estudiante que ofrece GitHub Education Pack.

### Otros

El archivo [SystemPrompt.md](./SystemPrompt.md) tiene las instruciones que debe seguir el chatbot.

En la carpeta [Manuales](./Manuales/) se encuantra una manuales creador por mí como ejemplo para alimentar al chatbot. 

En la carptea [imagenes](./imagenes/) hay capturas de pantalla que no he utilizado en la memorias

La nota de este proyecto fue un 9.
