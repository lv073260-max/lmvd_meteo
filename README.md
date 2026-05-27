# lmvd_meteo
imformacion del clima.
<div align="center">

# 🌦️ LMVD Meteo

### Tu clima en tiempo real — con precisión de Levante

[![Flutter](https://img.shields.io/badge/Flutter-3.10+-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.10+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![API](https://img.shields.io/badge/API-Open--Meteo-4CAF50?logo=cloudfoundry&logoColor=white)](https://open-meteo.com)
[![License](https://img.shields.io/badge/License-Privada-FF6D00)](/)

<br>

**LMVD Meteo** es una aplicación meteorológica para Android desarrollada en Flutter, diseñada para ofrecer datos climáticos de **alta precisión** — especialmente en zonas costeras del Mediterráneo donde los temporales de Levante exigen mediciones fiables de viento y ráfagas.

<br>

</div>

---

## ✨ Características

| Función | Descripción |
|---|---|
| 📍 **Geolocalización automática** | Detecta tu ubicación exacta por GPS y muestra el nombre de tu ciudad |
| 🌡️ **Clima actual detallado** | Temperatura, humedad, código meteorológico y descripción en español |
| 💨 **Viento de alta precisión** | Velocidad sostenida **+ ráfagas máximas** (crucial para temporales de Levante) |
| 🧭 **Brújula de dirección** | Indicador visual con rosa de los vientos y flecha de dirección del viento |
| ⏰ **Pronóstico 96 horas** | Previsión horaria de los próximos 4 días, agrupada por día |
| 📅 **Resumen diario (5 días)** | Temperaturas máx/mín, probabilidad de lluvia y viento máximo diario |
| 🎨 **Diseño premium** | Interfaz glassmorphism con gradientes azul-naranja y tipografía Outfit |
| 🚀 **Splash screen animada** | Pantalla de carga con logo personalizado y barra de progreso |

---

## 🌬️ Precisión del viento

A diferencia de otras apps meteorológicas que subestiman el viento en zonas costeras, **LMVD Meteo** está configurada para:

- 🔹 Utilizar los **modelos europeos de alta resolución** (ECMWF / AROME) — los mismos que usa Meteored internamente
- 🔹 Mostrar tanto el **viento sostenido** como las **ráfagas máximas** (`wind_gusts_10m`)
- 🔹 Colorear el indicador de viento según la intensidad:
  - 🟢 `< 20 km/h` — Suave
  - 🟡 `20-40 km/h` — Moderado
  - 🟠 `40-62 km/h` — Fuerte
  - 🔴 `> 62 km/h` — Muy fuerte / Temporal

---

## 🛠️ Stack Tecnológico

```
Flutter 3.10+          → Framework multiplataforma
Dart 3.10+             → Lenguaje de programación
Open-Meteo API         → Datos meteorológicos (gratuita, sin API key)
Nominatim (OSM)        → Geocodificación inversa (ciudad por coordenadas)
Geolocator             → Acceso al GPS del dispositivo
Google Fonts (Outfit)  → Tipografía moderna
Weather Icons          → Iconografía meteorológica
```


---

## 🌐 APIs utilizadas

| Servicio | Uso | Coste |
|---|---|---|
| [Open-Meteo](https://open-meteo.com) | Datos meteorológicos (actual + pronóstico) | ✅ Gratuita |
| [Nominatim (OpenStreetMap)](https://nominatim.openstreetmap.org) | Obtener nombre de ciudad por coordenadas | ✅ Gratuita |

> **Nota:** No se requiere ninguna API key. Ambos servicios son de acceso libre.

---

## 📱 Permisos requeridos (Android)

| Permiso | Motivo |
|---|---|
| `ACCESS_FINE_LOCATION` | Obtener coordenadas GPS para el pronóstico local |
| `ACCESS_COARSE_LOCATION` | Localización aproximada como fallback |
| `INTERNET` | Comunicación con las APIs meteorológicas |

---

## 🎨 Diseño

- **Barra superior:** Naranja LMVD (`#FF6D00`) con logo e icono de recarga
- **Fondo:** Gradiente azul profundo (`#1565C0` → `#0A2E6E` → `#070D18`)
- **Tarjetas:** Efecto glassmorphism con bordes semitransparentes
- **Tipografía:** [Outfit](https://fonts.google.com/specimen/Outfit) — moderna, limpia y profesional
- **Iconos:** [Weather Icons](https://pub.dev/packages/weather_icons) — iconografía meteorológica estándar WMO

---

## 📄 Licencia

Proyecto privado desarrollado por **LMVD**. Todos los derechos reservados.


Desarrollado con ⚡ por **LMVD** · 2026


