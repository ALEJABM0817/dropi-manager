# CLAUDE.md — Dropi Manager

Este archivo lo lee Claude Code automáticamente al abrir esta carpeta. Si eres Claude y acabas de abrir este proyecto (en este PC o en otro, por ejemplo tras moverlo en un pendrive), lee todo esto antes de tocar nada.

## De qué va

App interna para la operación de dropshipping del usuario (tiendas **Centrohogar** y **Zindra**, venta contra entrega en Colombia vía Dropi). Centraliza:

- **Pedidos de Dropi**: sube el export de Dropi (Excel), lo procesa y guarda en SQLite.
- **Públicos de Meta Ads**: a partir de esos pedidos ya cargados, genera listas de clientes para *Público personalizado* de Meta (alto/bajo valor, en riesgo, desinteresados, exclusión). Esto reemplaza a una app hermana más vieja (`dropi-meta-audiences`) — la lógica ya está portada a `backend/meta_audiences.py`, **no hace falta la otra carpeta ni copiarla**.
- **Finanzas**: gastos, ingresos, inversión publicitaria por cuenta/periodo, tasas DIAN, proyección de utilidad.
- **Multi-tienda**: cada tienda tiene su propio nivel de precios/ticket; no mezclar sin revisar `backend/main.py`.

## Stack y cómo correrlo

- **Backend real:** Python + FastAPI, todo en `backend/main.py` (puerto 3001). Usa SQLite en `backend/dropi.db`.
- **Frontend:** React + Vite en `frontend/` (puerto 3000).
- **⚠️ `backend/src/*.js` y `backend/package.json` son restos del commit inicial (Express/better-sqlite3) y ya NO se usan** — el backend real es `main.py`. No los edites pensando que son el backend activo.

Instalación en una máquina nueva (p. ej. tras mover el proyecto):
```powershell
cd backend
pip install -r requirements.txt
cd ..\frontend
npm install
```
Arrancar todo: doble clic en `start.bat` (o `./start.bat` desde la raíz) — levanta backend y frontend y abre el navegador en `http://localhost:3000`.

- `node_modules/` de `frontend/` y `backend/` **no viajan** con el proyecto (se excluyen a propósito al copiar/mover) — siempre hay que correr `npm install` después de mover o clonar el proyecto.
- Hay login (`/api/auth/login`); el primer arranque siembra un usuario admin en `main.py` (búscalo ahí si necesitas las credenciales — no se repiten aquí).
- `backend/dropi.db` tiene datos reales del negocio del usuario — no borrar ni truncar sin preguntar.

## Reglas de negocio clave (no cambiar sin preguntar)

- **`modo_valor: "entrega"`** → si el cliente *recibió* el pedido, es Alto valor (en venta contra entrega lo difícil es que reciban y paguen).
- **`piso_bajo_valor: 25000`** COP de utilidad neta — solo por debajo de eso es Bajo valor.
- Los clientes **nunca** van a la lista de exclusión de Meta; esa es solo para devoluciones/rechazos.
- Valor = utilidad neta (ganancia menos costo de devolución de flete).
- Trampas del export de Dropi: `VALOR FACTURADO` es el **flete**, no la venta; la venta real está en `VALOR DE COMPRA EN PRODUCTOS`. Teléfonos vienen a 10 dígitos (hay que anteponer `57`). Ciudades tipo `ARMENIA (Q)` hay que limpiarles el sufijo.
- Meta: nombre de público máx. 50 caracteres, descripción máx. 100. La etiqueta de público **no se puede poner por API** en listas de clientes — hay que subirla a mano en Ads Manager.

## Contexto adicional (si existe la carpeta `contexto-claude/`)

Si ves una carpeta `contexto-claude/` junto a este archivo, es porque este proyecto se trasladó desde otro equipo (pendrive) y ahí quedó:
- `memoria/` — los mismos archivos de memoria de Claude del equipo original (fórmulas ganadoras de campañas, detalle completo de las reglas de arriba).
- `sesion-actual-exportada.zip` — el historial completo de la conversación de Claude Code previa a la mudanza (transcript + subagentes), por si necesitas ver exactamente qué se decidió antes.

## Git

Repo con remoto en GitHub (`ALEJABM0817/dropi-manager`). El historial de commits (`git log`) es buena fuente de contexto sobre decisiones recientes — revísalo antes de asumir cómo funciona algo no documentado aquí.

## Qué puedes pedirle al usuario / proponer

Con este archivo ya tienes el panorama completo del proyecto, las reglas de negocio y cómo correrlo. Puedes seguir trabajando con normalidad: pedir el próximo export de Dropi a procesar, proponer mejoras al backend/frontend, revisar finanzas, generar públicos de Meta, etc. — no necesitas que el usuario te repita el contexto de negocio, ya está aquí.
