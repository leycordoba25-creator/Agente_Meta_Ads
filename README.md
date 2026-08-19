# Laboratorio — Construcción de un Agente Meta Ads en Visual Studio Code

**Elaborado por Leydis Córdoba — DC Consultorías SAS**  
**Material con fines exclusivamente académicos**  
Cel. 3106315167

## Objetivo

Este laboratorio guía al participante en la construcción de un agente para Meta Ads utilizando Visual Studio Code, Claude Code, Node.js y Meta Marketing API.

El participante define la información del negocio, genera un Prompt Maestro y aprende cómo un agente puede validar, preparar y posteriormente crear campañas en Meta de forma controlada.

## Archivo principal

Abre `index.html` en el navegador.

## Publicar con GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio de GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona publicación desde una rama.
4. Selecciona la rama principal y la carpeta raíz `/`.
5. Guarda.

GitHub podrá publicar `index.html` como página principal del laboratorio.

## Seguridad

Este repositorio no debe contener tokens reales ni archivos `.env`.

- `.gitignore` protege `.env`.
- `.env.example` muestra únicamente la estructura con valores `XXXXX`.
- Nunca publiques Access Tokens, App Secrets o credenciales reales.

## Fundamento

**Información + Reglas + Integración + Automatización + Aprobación + Seguimiento = Agente Operativo**

**Lo conocido se configura · Lo variable se pregunta · Lo crítico se aprueba**

## Versión

`V7_ACTIVO_GUIADO`

Incluye:

- flujo guiado para creativo nuevo;
- creación automática de `assets/approved/`;
- estado `PENDING_USER_UPLOAD` cuando la pieza aún no existe;
- ruta diferenciada para publicaciones existentes;
- selección de objetivo, destino, identidad y placements;
- validaciones para Instagram y WhatsApp;
- generación del Prompt Maestro;
- diseño UX orientado a aprendizaje.
