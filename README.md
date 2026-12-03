# 🦈 Tshark Básico: Triaje Forense de Red (.pcap)

Archivo de captura oficial para practicar análisis de tráfico en línea de comandos con **Tshark**, parte del laboratorio **[Domina Tshark: Wireshark en Consola para Cazar Amenazas](https://academy.ecucyber.com/journey/net-11-tshark-basico)** de **EcuCyber Academy**.

## 📦 Contenido del repositorio

* `corp_breach.pcap` — Captura de red sintética y controlada con tráfico DNS y múltiples flujos TCP/HTTP (incluyendo ruido legítimo y un incidente de exfiltración).

## 🎯 Escenario del reto

Un sensor perimetral capturó el tráfico de tres estaciones de trabajo corporativas. Entre consultas legítimas a la intranet y descargas de actualizaciones, uno de los equipos resolvió un dominio externo sospechoso por DNS y exfiltró un token de sesión mediante una petición `HTTP POST` dividida en **dos segmentos TCP consecutivos**.

Tu objetivo usando únicamente `tshark` en consola es identificar:

1. **La IP interna** de la estación de trabajo comprometida.
2. **El dominio DNS sospechoso** consultado por ese equipo.
3. **El token completo exfiltrado**, reensamblando el flujo TCP en texto legible.

## 🛠️ Requisitos

Tener instalado **Tshark** en Linux (Debian/Ubuntu):

```bash
sudo apt update && sudo apt install -y tshark
