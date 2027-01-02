---
created: 2027-01-01
updated: 2027-01-01
type: referencia
tags: [hermes, comandos, telegram]
---

# 🤖 Comandos de Hermes en este chat (Telegram)

> Lista generada desde la app el 01/01/2027 (v1.1.1). En el chat: `/help` muestra el menú y `/help skills` lista los comandos de skills. Los que reciben argumento se escriben `/comando texto`.

## 🧵 Sesión e historial
| Comando | Para qué |
|---|---|
| `/new` | Empezar sesión nueva (id + historial nuevos) |
| `/retry` | Reenviar el último mensaje |
| `/undo [N]` | Deshacer N turnos y re-preguntar (por defecto 1) |
| `/rollback` | Listar/restaurar checkpoints de archivos (`--all` los pisa) |
| `/discard` | Soltar un turno perdido tras un reinicio para que corra la cola |
| `/compress` | Comprimir el contexto (`here N` conserva N turnos, `--preview` muestra qué haría) |
| `/title <texto>` | Poner título a la sesión |
| `/resume <nombre>` | Retomar una sesión con nombre |
| `/branch` | Ramificar la sesión (`--here` se queda aquí) |
| `/topic` | Ver/usar temas por sesión en DM |
| `/save` | Exportar la conversación |

## 🎮 Control de la marcha
| Comando | Para qué |
|---|---|
| `/stop` | Interrumpir el turno en curso y parar subagentes/procesos |
| `/pause` | Parar todo global (emergencia); `/pause off` lo reanuda |
| `/queue <texto>` | Encolar un prompt para el próximo turno (sin interrumpir) |
| `/steer <texto>` | Inyectar mensaje tras la próxima herramienta (sin interrumpir) |
| `/bg <texto>` | Correr un prompt en sesión aparte en segundo plano |
| `/btw <texto>` | Preguntar aparte sobre la conversación sin interrumpirla |
| `/agents` | Ver agentes activos y tareas corriendo |
| `/busy` | Qué pasa con los mensajes mientras Hermes trabaja |
| `/mute` | Silenciar este chat hasta volver a mandarlo |

## 🧠 Modelo, razonamiento y salida
| Comando | Para qué |
|---|---|
| `/model` | Cambiar modelo (en la sesión; `--global` para dejar) |
| `/reasoning` | Nivel de razonamiento y si se muestra |
| `/fast` | Fast mode (normal/fast/auto/cold/ultrafast) |
| `/personality <nombre>` | Personalidad predefinida |
| `/voice` | Modo voz (respuestas habladas) |
| `/footer` | Ajustar el pie de metadatos en las respuestas |
| `/diff` | Ver los cambios de git del directorio |
| `/usage` | Uso de tokens y límites |
| `/context` | Vista del contexto: uso, categorías, compresión |
| `/status` | Estado de sesión, modelo, tokens |
| `/whoami` | Su acceso a comandos (admin/user) |
| `/profile` | Perfil activo y su carpeta |

## 🔐 Aprobaciones y memoria
| Comando | Para qué |
|---|---|
| `/approve [once/session/always/all]` | Aprobar un comando peligroso pendiente |
| `/deny [motivo]` | Negarlo (el motivo se le dice al agente) |
| `/yolo` | Alternar modo YOLO (sin aprobaciones) |
| `/approvals` | Ver o fijar el modo persistente de aprobación |
| `/memory` | Revisar memoria pendiente / cortar la compuerta |

## 🤖 Automatización
| Comando | Para qué |
|---|---|
| `/goal <texto>` | Meta que Hermes persigue turno a turno hasta cumplirla |
| `/loop <texto>` | Repetir un prompt a intervalo en esta sesión |
| `/plan <texto>` | Escribir un plan markdown en `.hermes/plans/` sin ejecutar |
| `/suggestions` | Ver automatizaciones sugeridas (aceptar/descartar) |
| `/blueprint` | Armar una automatización desde plantilla |
| `/review` | Subagente que revisa el trabajo recién hecho |
| `/refine` | Revisar la conversación y guardar lecciones en memoria/skills |
| `/moa <texto>` | Pasar un prompt por el preset Mixture of Agents |

## 📚 Skills y conocimiento
| Comando | Para qué |
|---|---|
| `/learn <texto>` | Aprender una skill reutilizable desde lo que describa |
| `/curator` | Mantenimiento de skills en segundo plano (status/run/pin/archive) |
| `/bundles` | Listar bundles de skills (alias `/<nombre>`) |
| `/reload [mcp/skills]` | Recargar `.env`, MCP o la lista de skills |
| `/init` | Generar/actualizar `AGENTS.md` desde el repo |
| `/kanban` | Tablero multi-perfil (tareas, enlaces, comentarios) |

## ⚙️ Sistema y plataformas
| Comando | Para qué |
|---|---|
| `/update` | Actualizar Hermes a la última versión |
| `/restart` | Reiniciar el gateway (drena antes) |
| `/version` | Ver la versión de Hermes |
| `/debug` | Reporte de diagnóstico (sin texto de logs); `/debug upload` comparte enlaces |
| `/platforms` | Estado de plataformas; pausar/reanudar reconexiones |
| `/sethome` | Fijar este chat como canal casa |
| `/autoprune` | Podar sesiones viejas automáticamente |
| `/login` · `/billing` | Cuenta Nous (sesión, saldo, plan) |
| `/insights` | Insights de uso y analítica |
| `/rtk` | Estado de reescritura RTK |
| `/help` | Ver comandos (`/help skills`, `/help <texto>`) |
