# 🎣 PhishLab

**PhishLab** es un analizador forense de correos electrónicos (`.eml`) que corre **100% en tu navegador**. Sube un correo sospechoso y obtén una puntuación de riesgo heurística, hallazgos explicados, análisis de URLs y hashes SHA-256 de los adjuntos — sin enviar nada a ningún servidor.

[![Demo en vivo](https://img.shields.io/badge/demo-GitHub%20Pages-3b82f6?logo=githubpages&logoColor=white)](https://TU_USUARIO.github.io/phishlab/)
![License](https://img.shields.io/badge/license-MIT-green)
![Single file](https://img.shields.io/badge/build-single%20HTML-blue)

---

## ✨ Características

- **🔐 100% local y privado**: el archivo `.eml` nunca sale de tu máquina. Todo el análisis ocurre en el navegador con JavaScript puro.
- **📨 Análisis de cabeceras**: detecta fallos en SPF, DKIM y DMARC a partir de `Authentication-Results` y `Received-SPF`.
- **🎭 Suplantación de identidad**: alerta cuando `From`, `Return-Path` y `Reply-To` no coinciden entre sí, o cuando un dominio imita marcas conocidas.
- **🔗 Análisis heurístico de URLs**: identifica acortadores, IPs directas, punycode, TLDs sospechosos, exceso de subdominios y palabras clave sensibles.
- **📎 Inspección de adjuntos**: extrae nombre, tamaño, extensión y calcula el **SHA-256** de cada archivo adjunto (útil para cadena de custodia o consulta en VirusTotal).
- **📊 Puntuación explicada**: score de 0 a 100 con nivel de riesgo (`BAJO`, `MEDIO`, `ALTO`, `CRÍTICO`) y el detalle de cada hallazgo.
- **🖥️ Sin dependencias**: un solo archivo `index.html`. Sin frameworks, sin build, sin npm.

## 🚀 Uso

### En línea (recomendado)

Abre directamente:

👉 **https://talleresycapacitaciones2025-ship-it.github.io/phish-analyzer/**

Sube un archivo `.eml` y presiona **Analizar**. El resultado aparece al instante.

### Local (offline)

Si prefieres correrlo sin conexión:

```bash
git clone https://github.com/TU_USUARIO/phishlab.git
cd phishlab

# Opción A: abrir con Firefox
firefox index.html

# Opción B: servir con Python (recomendado, evita restricciones de file://)
python3 -m http.server 8000
# Luego abre http://localhost:8000
