# 🕵️ Keylogger PowerShell C2 - Edición Ligera y Silenciosa

Keylogger funcional escrito en PowerShell con exfiltración vía TCP a un servidor C2. Diseñado para capturar pulsaciones de teclado en sistemas Windows, con soporte completo para el layout español, teclado numérico y detección de flancos para evitar repeticiones. Minimalista, sin dependencias externas y con bajo ruido en la red.

> ⚠️ **ADVERTENCIA LEGAL:** Este software se proporciona únicamente con fines educativos y de investigación en ciberseguridad (Red Team / Pentesting). El uso de este código para espiar o capturar datos sin el consentimiento explícito del propietario del sistema es ilegal. Úsalo solo en entornos controlados (como Hack The Box, laboratorios locales o máquinas virtuales) y con autorización expresa.

## 📋 Características

- **Auto-ocultación**: Se ejecuta en segundo plano sin ventana visible.
- **Captura global de teclas**: Utiliza `GetAsyncKeyState` de la API de Windows.
- **Detección de flancos**: Captura cada tecla exactamente una vez por pulsación, evitando el efecto rebote y las repeticiones.
- **Soporte completo del teclado español**: Letras, números, símbolos, teclado numérico (Numpad) y caracteres especiales (`ñ`, `ç`, `¡`, `´`, `@`, `#`, etc.).
- **Buffer inteligente**: Acumula las pulsaciones y envía solo cuando hay al menos 5 caracteres, cada 10-12 segundos.
- **Exfiltración TCP**: Conexión directa al servidor C2 configurado.
- **Manejo de errores**: Si la conexión falla, el buffer se conserva y se reintenta en el siguiente ciclo sin perder datos.
- **Sin dependencias externas**: Solo requiere PowerShell y .NET Framework (incluido en Windows).

## 🚀 Instalación y Uso

### 1. Configurar el servidor C2
Edita las primeras líneas del script `he5.ps1`:

```powershell
$C2_IP     = "IP"   # IP de tu servidor (Kali/Pwnbox)
$C2_PUERTO = PUERTO              # Puerto de escucha
