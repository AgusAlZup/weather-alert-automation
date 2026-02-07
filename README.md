# Weather Alert Automation - n8n

Una automatización simple pero útil que monitorea el clima y envía alertas cuando la temperatura es demasiado fría o caliente.

## Descripción

Este proyecto usa **n8n** para crear un workflow que:
- Obtiene el clima actual de una ciudad
- Verifica si la temperatura está fuera de los límites configurados
- Envía una notificación si es necesario

## Requisitos

- n8n 2.1.4 o superior
- Node.js 14+
- Una clave API de OpenWeatherMap (gratis en https://openweathermap.org)

## Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/weather-alert-automation.git
cd weather-alert-automation
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia n8n:
```bash
n8n start
```

4. Abre tu navegador en `http://localhost:5678`

## Configuración del Workflow

### Paso 1: Crear una credencial de OpenWeatherMap
- Ve a Credentials → New Credential
- Selecciona "OpenWeatherMap"
- Pega tu API key

### Paso 2: Crear el workflow con estos nodos:

1. **Trigger**: Schedule (ejecutar cada hora)
2. **HTTP Request**: Obtener datos del clima
3. **IF**: Verificar si temperatura < 0°C o > 30°C
4. **Slack/Email**: Enviar notificación

## Parámetros configurables

- `CITY`: Ciudad a monitorear (por defecto: Madrid)
- `TEMP_MIN`: Temperatura mínima (por defecto: 0°C)
- `TEMP_MAX`: Temperatura máxima (por defecto: 30°C)

## Licencia

MIT
