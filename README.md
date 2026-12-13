# Estrategia de Transformación Digital y Colaboración Corporativa — BioTec Andes

Este proyecto consolida una propuesta e implementación de colaboración corporativa para **BioTec Andes** (soluciones biotecnológicas aplicadas al sector agrícola), orientada a resolver cuellos de botella de comunicación entre laboratorios y centros operativos distribuidos. Incluye el análisis comparativo y despliegue de **Jitsi Meet** en **AWS EC2**, la automatización de salas, membresías y mensajes en **Cisco Webex** mediante **Python** y **Postman**, y la integración de un **widget de atención** en un portal web servido con **Nginx**.

## Componentes Implementados
- Análisis comparativo técnico-económico de plataformas de colaboración y selección de **Jitsi Meet**
- Despliegue de **Jitsi Meet** sobre **AWS EC2** (Ubuntu Server 22.04 LTS) con configuración de puertos, sala de espera (Lobby), contraseña y cifrado extremo a extremo (E2EE)[cite: 1]
- Script interactivo en **Python** (`menu_webex_biotec.py`) con menú en consola para crear salas, agregar usuarios y enviar mensajes vía API REST de Webex[cite: 1]
- Registro de bot corporativo (`Bot_Lopez_Mena_Munoz`) y prueba de envío de mensajes mediante **Postman**[cite: 1]
- Portal web corporativo con widget de **Webex** desplegado sobre **Nginx** en AWS[cite: 1]

## Requisitos
- **Python 3** instalado y librería `requests` (`pip install requests`)[cite: 1]
- Conexión a internet[cite: 1]
- Token de acceso de **Cisco Webex** (desde Webex for Developers) y cuenta/entorno en **AWS EC2** con Ubuntu Server 22.04 LTS / Nginx para las pruebas de infraestructura[cite: 1]

## Ejecución del Script
Abre una terminal y clona el repositorio ejecutando los siguientes comandos:

```bash
git clone [https://github.com/jumunozquinteros/Gestion-de-biblioteca.git](https://github.com/jumunozquinteros/Gestion-de-biblioteca.git)
cd Gestion-de-biblioteca
pip install requests
python menu_webex_biotec.py

Autores
Vanessa Mena / Sebastián López / José Manuel Muñoz

Asignatura: Telepresencia y Entornos Innovadores de Colaboración Humana (CUY6142) — Sección 002V

Duoc UC — Diciembre de 2026
