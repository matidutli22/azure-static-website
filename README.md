# Sitio Web Estático en Azure Storage — Portfolio Matías Dutli

Sitio web portfolio personal hospedado usando **Azure Storage Account** (`$web` static website hosting). Proyecto optimizado para presentar competencias en Microsoft Azure, Soporte IT y Cloud Computing.

🔗 **Sitio en vivo:** https://matiasportfolio01.z1.web.core.windows.net/

---

## 🎯 Características destacadas

- **Aestética Premium Cloud & Glassmorphic**: Interfaz moderna con paleta de colores oficial de Azure y soporte para **Modo Claro / Oscuro** con guardado de preferencia.
- **Terminal CLI Azure Simulado**: Shell interactivo integrado en el navegador para ejecutar comandos rápidos (`az status`, `skills`, `cert`, `contact`, `help`).
- **Diagrama de Arquitectura Interactivo**: Visualización clara del flujo de tráfico desde el usuario hasta el contenedor blob `$web`.
- **Acciones Rápidas**: Botón de copia directa para emails y comandos de despliegue en Azure CLI.
- **Página de Error 404 Personalizada**: Configurada en las propiedades del static website de Azure.

## 🛠️ Servicios y tecnologías

| Componente | Detalle |
|-----------|---------|
| **Azure Storage Account** | Standard, LRS, región Switzerland North |
| **Static Website Hosting** | Contenedor `$web`, index + 404 personalizada |
| **Frontend** | HTML5 + CSS3 (Glassmorphism design) + Vanilla JavaScript |
| **Tipografía** | Plus Jakarta Sans & Fira Code |

## 📐 Arquitectura de Despliegue

```
Usuario  ──►  URL pública Primary Endpoint (z1.web.core.windows.net)
                     │
                     ▼
         Azure Storage Account (LRS)
                     │
                     ▼
         Contenedor $web  ──►  index.html / 404.html / styles.css
```

## 📋 Comandos de Despliegue con Azure CLI

```bash
# 1. Activar el hosting de sitio estático en la Storage Account
az storage blob service-properties update \
  --account-name matiasportfolio01 \
  --static-website \
  --index-document index.html \
  --404-document 404.html

# 2. Subir o actualizar los archivos al contenedor $web
az storage blob upload-batch \
  --account-name matiasportfolio01 \
  --source . \
  --destination '$web'
```

---

*Proyecto Personal · Preparación Certificación AZ-900 · 2026*
