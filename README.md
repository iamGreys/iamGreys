# Greyson Guzmán · Portafolio

Desarrollo backend en Python, automatización y mejora de procesos. Ingeniería de Sistemas (UNAD, en curso). Cartagena, Colombia.

📫 [LinkedIn](https://linkedin.com/in/gguzman21) · 🌐 [slateprocessiq.com](https://slateprocessiq.com)

---

## SlateProcessIQ — automatización de facturación y pagos
Plataforma multiempresa que automatiza el ciclo de facturación de una EPS colombiana: descarga las facturas electrónicas, las lee, las valida y las envía a quien corresponde, y genera las planillas de pago con su consecutivo.

**Resultados en producción (2026):** más de 6.000 facturas y 330 planillas procesadas · más de 340 proveedores gestionados · un paquete de pago se procesa en unos 8 minutos de punta a punta y casi todos los documentos se guardan en segundos · unas 600 horas de trabajo manual ahorradas (estimado a partir de los minutos que tarda cada tarea a mano).

**Cómo está hecho**
- Tres bots en contenedores (descarga, envío y lectura de planillas) y un portal web.
- Python · FastAPI · PostgreSQL con seguridad por filas (RLS) · Playwright · OCR · IA local (Ollama) · Docker · Cloudflare Tunnel · MFA.
- Cola de trabajos con reintentos, alertas por correo, respaldos y pruebas automáticas.

> El código es privado (software de una empresa). Aquí solo se muestra la arquitectura y los resultados.

### Cómo se ve
> Capturas con **datos inventados** (empresa de ejemplo «Comercial Ejemplo S.A.S.»); no hay información real. El código es privado.

**El flujo de punta a punta:** la factura llega al buzón → el sistema la lee y la clasifica → se arma la planilla de pago con su consecutivo → todo queda en el tablero.

| | |
|---|---|
| ![Dashboard](img/slateprocessiq/01-dashboard.jpg) **Dashboard del mes:** facturas, monto y los 10 proveedores que más facturan. | ![Facturas](img/slateprocessiq/05-facturas.jpg) **Facturas:** todas las recibidas, con categoría, tipo y filtros. |
| ![Análisis del año](img/slateprocessiq/02-analisis-del-ano.jpg) **Análisis del año:** gasto por trimestre y mes, con avisos cuando un mes no es comparable. | ![Control de procesos](img/slateprocessiq/03-control-de-procesos.jpg) **Control de procesos:** qué llega, qué falta por planillar y cuánto llevan esperando. |
| ![Proveedores](img/slateprocessiq/06-proveedores.jpg) **Proveedores:** ficha, categoría, contrato y último movimiento. | ![Planillas](img/slateprocessiq/07-planillas.jpg) **Planillas de pago:** generadas por el sistema, con seguimiento de trámite y entrega. |
| ![Subir paquete](img/slateprocessiq/09-planillas-subir-paquete.jpg) **Subir paquete:** un ZIP con los soportes; el sistema los valida y genera la planilla. | ![Contratos](img/slateprocessiq/08-contratos.jpg) **Contratos:** vigencia y aviso cuando están por vencer. |

### Un caso de punta a punta (demostración)
Una factura de ejemplo entra al sistema, se guarda y se clasifica sola, se sube el paquete de soportes, el sistema lo valida y genera la planilla con su consecutivo, y el tablero se actualiza (66 → 67 facturas del mes).

![Flujo completo de la demostración](img/slateprocessiq/flujo-completo.gif)

| | |
|---|---|
| ![Paquete validado](img/slateprocessiq/flujo-06-validado.jpg) **Paquete validado:** vista previa de la planilla antes de numerarla, con los avisos del cotejo. | ![Planilla en la lista](img/slateprocessiq/flujo-09-planilla.jpg) **Planilla generada:** ya aparece en la lista con su número. |

**Y cuando algo falta, frena:** si a un paquete le faltan soportes, el sistema no genera la planilla y dice exactamente qué corregir.

![Paquete frenado por documentos faltantes](img/slateprocessiq/flujo-extra-frenado.jpg)

*Aclaración: el caso lo ejecutó el software real contra una base de prueba; la factura y el paquete se prepararon a mano y no se muestra la descarga desde el buzón ni el envío del correo.*

### Ahorro de tiempo (estimado)
El tablero calcula las horas de trabajo manual que evita. En la demostración, con esa factura y su planilla, pasa de 23,6 a 24,2 horas en el mes. Es un **estimado con supuestos de ejemplo** (12 minutos por factura y 25 por planilla, que cada empresa ajusta), no una medición. Del lado automático, validar el paquete y armar la planilla tardó 1,4 segundos en una prueba, sin contar reunir los soportes, subirlos ni revisar.

| Antes | Después |
|---|---|
| ![Antes](img/slateprocessiq/ahorro-antes.jpg) | ![Después](img/slateprocessiq/ahorro-despues.jpg) |

### Sigue creciendo hacia un ERP
El sistema se sigue desarrollando: ya tiene módulos de **inventario** (qué comprar y cuánto alcanza), **pasar a contabilidad** (archivo por lotes para el programa contable), **por revisar** (lo que el sistema no pudo decidir solo) y un **administrador de módulos** para encender solo lo que cada empresa usa.

| | | |
|---|---|---|
| ![Inventario](img/slateprocessiq/10-inventario.jpg) Inventario | ![Contabilidad](img/slateprocessiq/11-contabilidad.jpg) Pasar a contabilidad | ![Por revisar](img/slateprocessiq/12-por-revisar.jpg) Por revisar |
| ![Módulos](img/slateprocessiq/13-administrador-modulos.jpg) Administrador de módulos | ![Entrada](img/slateprocessiq/00-entrada.jpg) Acceso con doble verificación | |

## CareerPilot AI — asistente de búsqueda de empleo
Lee las alertas de empleo del correo (solo lectura), puntúa cada vacante con IA local y manda tarjetas a Telegram. Con «Me interesa» prepara la carta y las respuestas; la postulación final la hace la persona, para no arriesgar su cuenta. Aprende de las respuestas que le das, ignora alertas viejas, revisa el correo cada 30 minutos, responde a los botones al instante, lleva un resumen de postulaciones y cada persona puede usarlo con su propio correo y su propio bot de Telegram (acceso por invitación al repositorio privado).

Python · Telegram · Ollama · IMAP · SQLite · systemd · 21 pruebas automáticas · sin costo de IA de pago.

![Flujo de CareerPilot](img/careerpilot-flujo.svg)

**En acción** (vacantes y empresas de ejemplo): la tarjeta con puntaje y carta lista, los botones para decidir y el resumen de postulaciones.

![Tarjeta y resumen en Telegram](img/careerpilot-telegram.webp)

**Reglas de seguridad:** nunca inicia sesión en las plataformas, nunca envía una postulación (el último clic es de la persona), lee el correo en solo lectura y los datos personales no salen de la máquina.

---
*Todas las imágenes usan datos inventados.*
