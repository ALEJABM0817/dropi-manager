# CLAUDE.md — Dropi Manager

Este archivo lo lee Claude Code automáticamente al abrir esta carpeta. Si eres Claude y acabas de abrir este proyecto (en este PC o en otro, por ejemplo tras moverlo en un pendrive), lee todo esto antes de tocar nada.

## De qué va

App interna para la operación de dropshipping del usuario (tiendas **Centrohogar** y **Zindra**, venta contra entrega en Colombia). Centraliza pedidos de **dos plataformas** (Dropi y Mastershop) y:

- **Pedidos**: sube el export de Dropi o de Mastershop (Excel), lo procesa y guarda en SQLite. Cada plataforma tiene su propia carga independiente para el mismo período/tienda — subir Mastershop nunca borra ni mezcla los datos de Dropi, y viceversa (columna `platform` en `orders`/`product_orders`).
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

## Mastershop (segunda plataforma, además de Dropi)

Se agregó en 2026-12 para que la misma tienda pueda traer pedidos de Dropi y de Mastershop a la vez, siempre bajo las mismas reglas de arriba (alto/bajo valor, exclusión, etc.):

- **Dos archivos por carga, igual que Dropi**: "Órdenes (todas)" → `/api/orders/upload` y "Órdenes por Producto (con SKU)" → `/api/product-orders/upload`, ambos con `platform=mastershop` en el form. El selector Dropi/Mastershop vive en la página de Carga (`Upload.jsx`).
- **Mastershop no trae `GANANCIA` precalculada** (a diferencia de Dropi) — `compute_mastershop_financials()` en `main.py` la calcula desde las columnas crudas: `ganancia = (Precio Productos + Otros Cargos) − Costo de Productos − Valor de Envío − Comisión Plataforma − Comisiones Acuerdos Comerciales − Valor Automatizaciones`. **No incluye `Gasto Publicitario`** (para no duplicar la pauta, que se carga aparte en Finanzas) — si las cifras de Mastershop no cuadran con lo que espera el usuario, revisar esta fórmula con él antes de tocarla, es una aproximación.
- **Mapeo de estados** (`MASTERSHOP_ESTADO_MAP`): Entregada→ENTREGADO, Devuelta→DEVOLUCION, Cancelada→CANCELADO (excluido), Por Confirmar→PENDIENTE CONFIRMACION (excluido); Pendiente/Por Alistar/Por Recolectar/En Tránsito quedan tal cual, cuentan como "en proceso" — igual que cualquier estado no-final de Dropi.
- **Fechas**: "Fecha Orden" de Mastershop viene en `M/D/YYYY` (no `DD-MM-YYYY` como Dropi) — `extract_year_month()` ya distingue ambos formatos por el rango del día/mes.
- **Resumen de Cierre** y **Geografía de Pedidos**: pestañas Todo / Dropi / Mastershop (solo aparecen si el período tiene algo de Mastershop cargado) — filtran por `platform` todo excepto los costos/ingresos compartidos de toda la tienda (pauta, otros gastos/ingresos en Resumen; gasto publicitario por región en la pestaña Rentabilidad de Geografía), que solo se muestran en "Todo" — restarlos en una vista de una sola plataforma daría un total negativo falso (ya pasó, ver el commit que lo arregló). Tendencias, Recomendaciones y Errores de Despacho todavía no tienen selector propio y siempre muestran el combinado.

## Contexto adicional (si existe la carpeta `contexto-claude/`)

Si ves una carpeta `contexto-claude/` junto a este archivo, es porque este proyecto se trasladó desde otro equipo (pendrive) y ahí quedó:
- `memoria/` — los mismos archivos de memoria de Claude del equipo original (fórmulas ganadoras de campañas, detalle completo de las reglas de arriba).
- `sesion-actual-exportada.zip` — el historial completo de la conversación de Claude Code previa a la mudanza (transcript + subagentes), por si necesitas ver exactamente qué se decidió antes.

## Git

Repo con remoto en GitHub (`ALEJABM0817/dropi-manager`). El historial de commits (`git log`) es buena fuente de contexto sobre decisiones recientes — revísalo antes de asumir cómo funciona algo no documentado aquí.

## Qué puedes pedirle al usuario / proponer

Con este archivo ya tienes el panorama completo del proyecto, las reglas de negocio y cómo correrlo. Puedes seguir trabajando con normalidad: pedir el próximo export de Dropi a procesar, proponer mejoras al backend/frontend, revisar finanzas, generar públicos de Meta, etc. — no necesitas que el usuario te repita el contexto de negocio, ya está aquí.
