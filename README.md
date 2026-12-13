# Estrategia de Transformación Digital y Colaboración Corporativa — BioTec Andes

**Asignatura:** Telepresencia y Entornos Innovadores de Colaboración Humana (CUY6142)  
**Sección:** 002V  
**Integrantes:** Vanessa Mena / Sebastián López / José Manuel Muñoz  
**Fecha:** Diciembre de 2026  

---

## Descripción del Proyecto

Este repositorio consolida la arquitectura, scripts de automatización e integración web desarrollados para resolver los cuellos de botella de comunicación interna entre los laboratorios y centros operativos distribuidos de **BioTec Andes**.

La solución se estructura en tres componentes principales:
1. **Análisis Comparativo y Selección de Plataforma:** Evaluación técnico-económica de soluciones de videoconferencia, seleccionando **Jitsi Meet** por su soberanía de datos, licenciamiento abierto (Apache 2.0) y bajo consumo de recursos.
2. **Despliegue de Jitsi Meet en AWS EC2:** Implementación sobre Ubuntu Server 22.04 LTS con cifrado en tránsito/extremo a extremo (E2EE), sala de espera (Lobby) y protección por contraseña.
3. **Automatización e Integración con Cisco Webex:**
   - Script interactivo en Python (`menu_webex_biotec.py`) para gestionar salas, membresías y mensajes mediante la API REST de Webex.
   - Bot corporativo (`Bot_Lopez_Mena_Munoz`) validado mediante peticiones HTTP POST en Postman.
   - Widget de atención al cliente de Webex integrado en un portal web corporativo desplegado sobre Nginx en AWS EC2.

---

## Estructura del Repositorio

```text
biotec-andes-telepresencia/
├── README.md
├── .gitignore
├── docs/
│   └── README.md
├── parte-1-comparativa/
│   └── matriz_comparativa_plataformas.csv
├── parte-2-jitsi-aws/
│   └── guia_despliegue_jitsi_aws.md
└── parte-3-webex/
    ├── python/
    │   ├── menu_webex_biotec.py
    │   ├── requirements.txt
    │   └── .env.example
    ├── postman/
    │   └── webex_bot_biotec.postman_collection.json
    └── web-widget/
        ├── index.html
        ├── styles.css
        └── script.js
```

---

## Requisitos y Ejecución Rápida (Módulo Python)

1. Ingresar a la carpeta del script:
   ```bash
   cd parte-3-webex/python
   ```
2. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Configurar el token de acceso de Webex (puede usarse una variable de entorno o editarse según `.env.example`):
   ```bash
   export WEBEX_ACCESS_TOKEN="TU_TOKEN_DE_WEBEX"
   ```
4. Ejecutar el menú interactivo:
   ```bash
   python menu_webex_biotec.py
   ```

---

## Nota de Seguridad

Por buenas prácticas de seguridad, todos los tokens de acceso (`ACCESS_TOKEN` / `TOKEN_ATENCION`) han sido omitidos y reemplazados por variables de entorno o marcadores de ejemplo. Nunca suba credenciales activas a repositorios públicos.
