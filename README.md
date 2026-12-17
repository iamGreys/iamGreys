# Greyson Guzmán · Portafolio

Desarrollo backend en Python, automatización y mejora de procesos. Ingeniería de Sistemas (UNAD, en curso). Cartagena, Colombia.

📫 [LinkedIn](https://linkedin.com/in/gguzman21) · 🌐 [slateprocessiq.com](https://slateprocessiq.com)

---

## SlateProcessIQ — automatización de facturación y pagos
Plataforma multiempresa que automatiza el ciclo de facturación de una EPS colombiana: descarga las facturas electrónicas, las lee, las valida y las envía a quien corresponde, y genera las planillas de pago con su consecutivo.

**Resultados (2026):** más de 6.000 facturas y 330 planillas procesadas · unas 600 horas de trabajo manual ahorradas (estimado).

**Cómo está hecho**
- Tres bots en contenedores (descarga, envío y lectura de planillas) y un portal web.
- Python · FastAPI · PostgreSQL con seguridad por filas (RLS) · Playwright · OCR · IA local (Ollama) · Docker · Cloudflare Tunnel · MFA.
- Cola de trabajos con reintentos, alertas por correo, respaldos y pruebas automáticas.

> El código es privado (software de una empresa). Aquí solo se muestra la arquitectura y los resultados.

## CareerPilot AI — asistente de búsqueda de empleo
Lee las alertas de empleo del correo (solo lectura), puntúa cada vacante con IA local y manda tarjetas a Telegram. Con «Me interesa» prepara la carta y las respuestas; la postulación final la hace la persona, para no arriesgar su cuenta. Aprende de las respuestas que le das, ignora alertas viejas, revisa el correo cada 30 minutos, responde a los botones al instante, lleva un resumen de postulaciones y cada persona puede usarlo con su propio correo y su propio bot de Telegram (acceso por invitación al repositorio privado).

Python · Telegram · Ollama · IMAP · SQLite · systemd · 21 pruebas automáticas · sin costo de IA de pago.

![Flujo de CareerPilot](img/careerpilot-flujo.svg)

**En acción** (vacantes y empresas de ejemplo): la tarjeta con puntaje y carta lista, los botones para decidir y el resumen de postulaciones.

![Tarjeta y resumen en Telegram](img/careerpilot-telegram.webp)

**Reglas de seguridad:** nunca inicia sesión en las plataformas, nunca envía una postulación (el último clic es de la persona), lee el correo en solo lectura y los datos personales no salen de la máquina.

---
*Capturas del portal de SlateProcessIQ (con una empresa inventada): próximamente.*
