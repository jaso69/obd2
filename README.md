# OBD2Desk

**Web: https://www.obd2desk.com** · [English below](#english)

Programa gratuito para Windows y Linux para diagnosticar el coche desde el portátil:

- **VAG antiguos con cable KKL** (KW1281): SEAT, VW, Audi y Skoda hasta ~2004. Averías de todas las
  centralitas, valores medidos, test de actuadores, ajustes básicos, adaptación y codificación.
- **Cualquier coche con OBD2 y un ELM327** (USB, Bluetooth o WiFi): averías con su significado, datos
  congelados, monitores para la ITV, valores en directo y escaneo de todas las centralitas por CAN
  (VAG, Renault, Dacia, Peugeot y Citroën).
- **Asistente de IA** que lee las averías y los valores y te guía en el diagnóstico.

## Descargar

En [Releases](https://github.com/jaso69/obd2/releases/latest):

- **Windows 10/11 (64 bits)**: `OBD2Desk.exe`. Se ejecuta sin instalar.
- **Linux (64 bits)**: `OBD2Desk-vX.Y.Z-linux-x86_64.tar.gz`:
  ```
  tar xzf OBD2Desk-*-linux-x86_64.tar.gz
  cd OBD2Desk && ./instalar.sh
  ```

Guía de uso, qué cable comprar y problemas frecuentes: https://www.obd2desk.com

## Informar de un problema

Abre un [issue](https://github.com/jaso69/obd2/issues). Si es de comunicación con el coche, marca
«Mostrar comunicación detallada (depuración)» en la pestaña Registro, repite la prueba y adjunta el registro.

## Licencia

© 2026 jaso69. Uso gratuito, también profesional; no se permite venderlo, redistribuirlo ni modificarlo
(ver [LICENSE](LICENSE)). Componentes de terceros: [TERCEROS.txt](TERCEROS.txt). Este repositorio solo
contiene las descargas; el código fuente no es público.

---

## English

Free program for Windows and Linux to diagnose your car from a laptop: older VAG cars with a **KKL cable**
(KW1281) and **any OBD2 car with an ELM327**, including a scan of every control unit over CAN, with an
**AI assistant**. Website: https://www.obd2desk.com/en/

- **Download**: [Releases](https://github.com/jaso69/obd2/releases/latest) (`OBD2Desk.exe` for Windows
  10/11, `.tar.gz` package for Linux).
- **Report a problem**: open an [issue](https://github.com/jaso69/obd2/issues).
- **Licence**: © 2026 jaso69. Free to use, also professionally; selling, redistributing or modifying it is
  not allowed (see [LICENSE](LICENSE)). Third-party components: [TERCEROS.txt](TERCEROS.txt). This
  repository only holds the downloads; the source code is not public.
