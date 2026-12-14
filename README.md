# 🎣 PhishLab

**PhishLab** es un analizador forense de correos electrónicos (`.eml`) que corre **100% en tu navegador**. Sube un correo sospechoso y obtén una puntuación de riesgo heurística, hallazgos explicados, análisis de URLs y hashes SHA-256 de los adjuntos — sin enviar nada a ningún servidor.

[![Demo en vivo](https://img.shields.io/badge/demo-GitHub%20Pages-3b82f6?logo=githubpages&logoColor=white)](https://h1.nu/1Dm94)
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

## ¿Qué detecta?
PhishLab aplica reglas heurísticas sobre el .eml y suma puntos según la severidad de cada señal:

## Categoría	Señales detectadas	Peso
Autenticación	SPF, DKIM o DMARC con fail / softfail	+20 c/u
Coherencia	Dominio From ≠ Return-Path	+15
Coherencia	Reply-To apunta a otro dominio	+10
URLs	Acortador conocido (bit.ly, tinyurl, etc.)	+20
URLs	IP directa en lugar de dominio	+25
URLs	TLD sospechoso (.tk, .xyz, .zip, etc.)	+15
URLs	Dominio punycode (xn--)	+20
URLs	Exceso de subdominios	+10
URLs	Palabras clave sensibles (login, verify, secure…)	+5
Adjuntos	Extensión peligrosa (.exe, .scr, .js, .docm…)	+30
Suplantación	Dominio imita marca conocida (paypal, banc, cne…)	+10
Volumen	Más de 8 URLs en el cuerpo	+10
La puntuación se cap a 100 y se clasifica así:

## Score	Nivel	Significado
0–24	🟢 BAJO	Sin señales relevantes
25–49	🟡 MEDIO	Revisar con atención
50–74	🟠 ALTO	Probable phishing
75–100	🔴 CRÍTICO	Phishing muy probable

## 🚀 Uso

### En línea (recomendado)

Abre directamente:

👉 **https://h1.nu/1Dm94**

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
