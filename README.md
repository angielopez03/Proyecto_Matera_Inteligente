# 🌱 PlantTech: Matera Inteligente

Plataforma IoT full-stack orientada al monitoreo y cuidado de plantas en tiempo real. El sistema recibe lecturas ambientales desde un microcontrolador **ESP32** (temperatura, humedad ambiental y luz), las evalúa dinámicamente según la especie de cada planta, transmite actualizaciones en vivo mediante **WebSockets** y motiva el cuidado diario a través de un sistema de **gamificación estilo Tamagotchi**.

---

## ✨ Características Principales

* **Monitoreo en tiempo real (WebSockets):** Las lecturas enviadas por el ESP32 actualizan automáticamente la colección de plantas, el detalle, el historial y el diagnóstico sin recargar la página.
* **Vinculación segura mediante QR:** Emparejamiento en dos pasos con códigos temporales (`PT1:<id>:<codigo>`), credenciales hasheadas en el servidor y confirmación física obligatoria desde el botón `BOOT` del ESP32.
* **Soporte multi-planta con un solo dispositivo:** Permite desvincular o reasignar el mismo ESP32 entre distintas plantas de tu colección, con recuperación automática al modo QR desde el firmware.
* **Gamificación (Tamagotchi):**
  * Carita y estado de ánimo dinámico según los sensores (`FELIZ`, `SOFOCADA`, `CON_FRIO`, `DORMIDA` en reposo nocturno, etc.).
  * Sistema de experiencia (XP), niveles y etapas de evolución (*Semilla → Brote → Planta joven → Planta adulta → En floración*).
  * Minijuego táctil con tope diario de XP para premiar la constancia sin reemplazar el cuidado real de la planta.
* **Evaluación ambiental (DHT22 + LDR):** Rangos óptimos, alertas y recomendaciones adaptadas a **humedad relativa del ambiente**, temperatura e iluminación interior, incluyendo política de reposo nocturno.
* **Interfaz Web Mobile-First:** Diseño adaptable con menú lateral (drawer) para navegar entre *Mis plantas*, *Añadir planta* y *Ajustes*.

---

## 🏛️ Arquitectura del Software

El backend implementa **Arquitectura Hexagonal (Puertos y Adaptadores)**. El núcleo del negocio (**Dominio** y **Casos de Uso**) está completamente desacoplado de Flask, SQLAlchemy, JWT o detalles de hardware, comunicándose mediante interfaces (`Protocol` en Python) inyectadas desde un contenedor de dependencias.

```text
Presentación (Flask REST + WebSockets) → Aplicación (Casos de Uso) → Dominio (Reglas) ← Infraestructura (SQL/CSV/JWT/ESP32)
```

---

## 📁 Estructura del Proyecto

```text
Arq_software_proyecto/
├── backend/
│   ├── aplicacion/        # Casos de uso (Login, Plantas, Mediciones, QR, Minijuego)
│   ├── dominio/           # Entidades, objetos de valor, servicios de evaluación y gamificación
│   ├── infraestructura/   # Adaptadores SQLAlchemy/CSV, seguridad (JWT/hasher), reloj y contenedor
│   ├── presentacion/      # Controladores REST, WebSockets (/ws/mediciones), DTOs y validadores
│   ├── tests/             # Pruebas unitarias y de integración (dominio, aplicación, API, WS, QR)
│   ├── app.py             # Punto de entrada de la aplicación Flask
│   ├── seed.py            # Script para inicializar especies, usuario y planta de prueba
│   ├── Procfile           # Configuración de despliegue con Gunicorn (1 worker, 100 threads)
│   └── requirements.txt   # Dependencias de Python
├── firmware/
│   ├── main.cpp           # Firmware ESP32 (DHT22, LDR, OLED SSD1306, QR, WiFiManager, HTTPS)
│   ├── platformio.ini     # Configuración y librerías de PlatformIO
│   └── diagram.json       # Esquema de conexiones para simulación
├── frontend/
│   ├── js/                # Cliente asíncrono (config.js, api.js, app.js)
│   ├── styles.css         # Estilos mobile-first y menú lateral
│   └── index.html         # Aplicación web estática (SPA)
├── simulador_esp32.py     # Simulador de lecturas IoT para pruebas locales sin hardware
└── README.md
```

---

## 🔌 Hardware y Montaje (ESP32)

| Componente | Pin ESP32 | Función |
| :--- | :--- | :--- |
| **OLED SSD1306 (I2C)** | `GPIO 21` (SDA) / `GPIO 22` (SCL) | Muestra lecturas, diagnósticos y el QR de vinculación. |
| **Sensor DHT22** | `GPIO 4` | Mide temperatura (°C) y humedad ambiental (%). |
| **Módulo LDR** | `GPIO 34` (ADC1) | Mide nivel aproximado de luz interior (lux). |
| **Botón `BOOT`** | `GPIO 0` (integrado) | `3s` al arrancar: borra WiFi · `5s` encendido: modo QR · `2s` tras escanear: aprueba vínculo. |

El firmware muestrea los sensores cada **2 segundos** y envía al backend el promedio de las muestras válidas cada **10 segundos**. Si una lectura del DHT22 falla (`NaN`), se excluye del promedio sin afectar los demás sensores.

---

## 🚀 Guía de Ejecución Local

Para correr el entorno completo en desarrollo, abre tres terminales:

### 1. Backend y Base de Datos (Terminal 1)
```bash
cd backend
python3 -m venv venv
source venv/bin/activate   # En Windows: venv\Scripts\activate
pip install -r requirements.txt

# Poblar la base de datos inicial (usuario de prueba y tabla de especies)
python3 seed.py

# Iniciar servidor Flask + WebSockets
python3 app.py
```
El servidor quedará disponible en `http://localhost:5000`.

* **Credenciales de prueba (`seed.py`):** `prueba@planttech.com` / `12345`
* **Persistencia de especies:** Configurada por defecto con `TIPO_PERSISTENCIA=SQL` (también soporta `CSV` leyendo `backend/infraestructura/persistencia/especies.csv`).

### 2. Hardware Real o Simulado (Terminal 2)
* **Con ESP32 físico:** Compila y sube `firmware/main.cpp` usando **PlatformIO**. Si no hay red WiFi guardada, el ESP32 abrirá el portal cautivo `Matera-Setup` en `192.168.4.1`.
* **Sin hardware (Simulador):**
  ```bash
  python3 simulador_esp32.py
  ```
  *(Envía lecturas cada 5 segundos mezclando casos saludables, críticos y errores intencionales para validar el manejo de excepciones).*

### 3. Frontend (Terminal 3 / Live Server)
Sirve la carpeta `frontend/` usando **Live Server** en VS Code (necesario en `localhost` o `HTTPS` para habilitar la cámara del navegador al escanear el QR). El cliente apunta automáticamente a `http://localhost:5000` en local y a Railway en producción.

> **Nota para Live Server:** Configura `.vscode/settings.json` para ignorar archivos `*.db` y evitar que la página se recargue cada vez que SQLite guarde una medición.

URL de la app desplegada: https://planttech-lmc.netlify.app
---

## 📡 Endpoints Principales de la API (v1)

| Método | Ruta | Autenticación | Descripción |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/usuarios/registro` | Pública | Registra un nuevo usuario. |
| `POST` | `/api/v1/usuarios/login` | Pública | Autentica al usuario y retorna el token JWT. |
| `GET` | `/api/v1/especies` | Pública | Lista las especies soportadas y sus rangos de referencia. |
| `GET` / `POST` | `/api/v1/plantas` | JWT | Lista las plantas del usuario o crea una nueva. |
| `GET` / `DELETE` | `/api/v1/plantas/<id>` | JWT | Consulta el detalle de una planta o la elimina con su historial. |
| `GET` | `/api/v1/plantas/<id>/historial` | JWT | Devuelve el historial de mediciones y diagnósticos. |
| `POST` | `/api/v1/plantas/<id>/minijuego` | JWT | Registra el puntaje del minijuego y otorga XP (con tope diario). |
| `POST` | `/api/v1/plantas/<id>/dispositivo` | JWT | Reclama una sesión de vinculación leyendo el QR del ESP32. |
| `GET` / `DELETE` | `/api/v1/plantas/<id>/dispositivo/vinculaciones/<sesion>` | JWT | Consulta o cancela una solicitud de vinculación pendiente. |
| `DELETE` | `/api/v1/plantas/<id>/dispositivo` | JWT | Desvincula el ESP32 de la planta. |
| `POST` | `/api/v1/dispositivos/<id>/vinculacion/preparar` | Token + Código | El ESP32 registra la sesión temporal antes de mostrar el QR. |
| `POST` | `/api/v1/dispositivos/<id>/vinculacion/confirmar` | Token + Código + `BOOT` | El ESP32 consulta o aprueba físicamente la vinculación. |
| `POST` | `/api/v1/dispositivos/<id>/mediciones` | Token de dispositivo | Recibe las lecturas de sensores del ESP32. |
| `WS` | `/api/v1/ws/mediciones` | JWT (primer mensaje) | Transmite en vivo las mediciones aceptadas al propietario. |
| `GET` | `/health` | Pública | Verificación de estado del servicio. |

---

## 🔒 Flujos Clave del Sistema

### Vinculación Segura mediante QR
1. Al iniciar sin vínculo (o al mantener `BOOT` 5s), el ESP32 genera un `device_id` y un `device_token` único guardado en su memoria NVS (`Preferences`).
2. Envía por HTTPS el hash del token y el hash de un código temporal de 5 minutos al backend (`/vinculacion/preparar`).
3. La pantalla OLED dibuja el QR con el formato `PT1:<id>:<codigo>` (**nunca expone el token permanente**).
4. El usuario escanea el QR desde la app (Chrome/Edge con `BarcodeDetector` sobre `HTTPS` o `localhost`) y aprueba físicamente manteniendo `BOOT` **2 segundos** en el ESP32.
5. Si el dispositivo se desvincula desde la web, el backend rechaza la siguiente lectura (`401`/`404`) y el firmware limpia su estado local para volver a mostrar el QR automáticamente.

### Contrato de `POST /api/v1/dispositivos/<id>/mediciones`
Requiere cabecera `X-Device-Token: <token>` y cuerpo JSON `{"valores": {"temperatura": 22.5, "humedad": 55.0, "luz": 800.0}}` (admite conjuntos parciales si algún sensor está desconectado).

| Situación | HTTP | Código `error` |
| :--- | :---: | :--- |
| Medición válida (se evalúa y guarda) | `201` | — |
| Falta cabecera `X-Device-Token` | `401` | `AUTORIZACION_DENEGADA` |
| Dispositivo no vinculado o token inválido | `401` | `DISPOSITIVO_NO_AUTORIZADO` |
| Cuerpo inválido o `valores` vacío | `400` | `PARAMETRO_AUSENTE` |
| Valor `null`, booleano, texto, `NaN` o infinito | `400` | `VALOR_NO_NUMERICO` |
| Parámetro no definido para la especie | `400` | `PARAMETRO_DESCONOCIDO` |
| Valor fuera de los límites físicos `[minimo, maximo]` | `400` | `VALOR_FUERA_DE_RANGO_FISICO` |
| Error inesperado del servidor | `500` | `ERROR_INTERNO` |

---

## 🧪 Pruebas Automatizadas

Las pruebas corren sobre bases de datos SQLite temporales en memoria/disco sin afectar `matera.db`, cubriendo dominio, casos de uso, adaptadores SQL/CSV, vinculación QR y WebSockets:

```bash
cd backend
source venv/bin/activate
pytest -v
```
