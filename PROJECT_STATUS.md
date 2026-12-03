# PROJECT_STATUS — League of Legends Wrapped 2026

_Última actualización: 2026-12-03_

## Objetivo
Web donde el usuario introduce su Riot ID (nombre#tag) y recibe un resumen animado de su año en League of Legends, estilo Spotify Wrapped, con identidad visual propia.

- Periodo: 1 dic 2025 → 1 dic 2026 (ya cerrado; los datos no cambiarán).
- Alcance de partidas: **solo Grieta del Invocador en ranked** (Solo/Dúo = queue 420, Flex = queue 440).

## Repositorio
- URL: https://github.com/Rikiru1330/Wrapped-Lol.git (rama `main`).
- Regla: la clave de Riot nunca se versiona (`.env` está en `.gitignore`); solo se sube `.env.example` sin valores reales.
- Regla: no se hacen commits ni pushes sin autorización del usuario.

## Alcance y despliegue
- Objetivo inicial: uso local con amigos (opción A).
- Aspiración: versión pública (opción B), solo si Riot aprueba el producto y es fiable. Si no, nos quedamos en A.
- La arquitectura no debe depender de A ni de B.

## Arquitectura y tecnologías elegidas
- Backend: Spring Boot 3 (Java 21).
- Base de datos: PostgreSQL.
- Frontend: React + Vite + Framer Motion.
- Cola/caché: sin Redis por ahora (cola interna del backend).
- Docker Compose: `frontend`, `backend`, `db`.
- Generación de vídeo / compartir: **sin decidir** (se presentarán alternativas).

## Decisiones técnicas
| Decisión | Motivo |
|---|---|
| Spring Boot + PostgreSQL + React/Vite | Backend conocido por el usuario, buen soporte de tareas y límites de peticiones; React ideal para animaciones. |
| Solo ranked en Grieta (420/440) | Menos partidas, descarga más rápida y estadísticas más comparables. |
| Sin Redis inicialmente | Pocos usuarios; se añade si pasamos a público. |
| Persistir partidas descargadas | Evitar repetir llamadas a Riot y respetar rate limits. |

## Estadísticas previstas y viabilidad (pendiente de verificar con la API real)
| Estadística | Fuente | Estado |
|---|---|---|
| Campeón del año | Match-V5 | Por verificar |
| Mejor compañero | Match-V5 (puuid de aliados, mínimo de partidas juntos) | Por verificar |
| Tiempo muerto | `totalTimeSpentDead` | Por verificar |
| Granja | `totalMinionsKilled` + `neutralMinionsKilled` | Por verificar |
| K/D/A | Match-V5 | Por verificar |
| Pentakills | `pentaKills` | Por verificar |
| Top 5 % victorias | Match-V5 (mínimo de partidas por campeón) | Por verificar |
| Personalidad | Derivada de las anteriores | Por diseñar |
| Skins | No disponible públicamente en la API de Riot | Pendiente de decidir alternativa |

## Limitaciones conocidas
- Rate limit de la clave de desarrollo: ~20 req/s y 100 req/2 min; clave caduca cada 24 h.
- `matchlist` devuelve máx. 100 IDs por llamada.
- Riot conserva el historial de partidas un tiempo limitado (~2 años, por confirmar).
- Publicar requiere registrar el producto en Riot y obtener clave de producción.
- Skins: no hay endpoint público de inventario.

## Fases
- [ ] Fase 0: Validar la API con clave real (Account-V1 y una partida).
- [ ] Fase 1: Esqueleto del proyecto y Docker Compose.
- [ ] Fase 2: Backend: Riot ID → PUUID y descarga paginada con control de rate limit.
- [ ] Fase 3: Agregación de estadísticas y caché.
- [ ] Fase 4: Cola de trabajos, progreso y errores.
- [ ] Fase 5: Frontend: diseño, pantallas y animaciones.
- [ ] Fase 6: Pantalla final de personalidad y método de compartir/exportar.
- [ ] Fase 7: Pulido, seguridad y registro del producto en Riot.

## Funcionalidades implementadas
Ninguna todavía.

## Problemas encontrados y soluciones
Ninguno todavía.

## Tareas pendientes
Todas las fases anteriores.

## Próximo paso exacto
Fase 0: obtener una clave de desarrollo en https://developer.riotgames.com y comprobar con una llamada real a Account-V1 que funciona con tu Riot ID.
