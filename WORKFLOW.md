# Workflow: Alertas de Clima

## ¿Qué hace?

Monitorea la temperatura de una ciudad cada hora y envía una alerta si está muy fría o muy caliente.

## Nodos necesarios

1. **Schedule Trigger** - Se ejecuta cada hora
2. **HTTP Request** - Obtiene el clima de OpenWeatherMap
3. **IF** - Verifica si la temperatura es extrema
4. **Slack/Email** - Envía la notificación

## URLs útiles

- OpenWeatherMap API: https://openweathermap.org/api
- Documentación n8n: https://docs.n8n.io

## Variables de entorno (.env)
```
OPENWEATHER_API_KEY=tu_clave_aqui
WEATHER_CITY=Madrid
TEMP_MIN=0
TEMP_MAX=30
```

## Próximos pasos

1. Obtén API Key gratis en OpenWeatherMap
2. Crea el archivo .env basado en .env.example
3. Abre n8n y crea el workflow con los nodos listados arriba
