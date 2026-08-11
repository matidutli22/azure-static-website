# Sitio web estático en Azure Storage

Hospedaje de un CV-portfolio personal usando **Azure Storage Account** con la función de *static website hosting*. Primer proyecto de una serie orientada a demostrar competencias en Microsoft Azure de cara a roles de IT Support y Cloud.

🔗 **Sitio en vivo:** https://matiasportfolio01.z1.web.core.windows.net/

---

## 🎯 Qué demuestra este proyecto

- Creación y configuración de una **Storage Account** en Azure
- Uso de **contenedores blob** (`$web`) para servir contenido web
- Activación de **static website hosting** (documento índice + página de error)
- Publicación de un sitio accesible públicamente sin necesidad de un servidor web tradicional

## 🛠️ Servicios y tecnologías

| Componente | Detalle |
|-----------|---------|
| **Azure Storage Account** | Standard, LRS, región Switzerland North |
| **Static Website Hosting** | Contenedor `$web`, index + 404 personalizada |
| **Frontend** | HTML5 + CSS3 (responsive, sin frameworks) |

## 📐 Cómo funciona (arquitectura)

```
Usuario  ──►  URL pública (Primary endpoint)
                     │
                     ▼
         Azure Storage Account
                     │
                     ▼
         Contenedor $web  ──►  index.html / 404.html / styles.css
```

Azure Blob Storage está pensado para guardar archivos, pero con *static website hosting*
activado sirve esos archivos como un sitio web. No hay un servidor corriendo: los archivos
se entregan directo desde el storage, lo que hace el hosting extremadamente económico.

## 📋 Pasos realizados

1. Crear un **Resource Group** (`rg-portfolio-web`) para agrupar los recursos.
2. Crear una **Storage Account** (Standard / LRS / Switzerland North).
3. Activar **Static website** en *Data management*, con `index.html` como documento índice
   y `404.html` como página de error.
4. Subir los archivos (`index.html`, `styles.css`, `404.html`) al contenedor `$web`.
5. Verificar el sitio en el **Primary endpoint**.

### Alternativa por CLI (Azure CLI)

Los mismos pasos se pueden automatizar por línea de comandos:

```bash
# Activar el hosting de sitio estático
az storage blob service-properties update \
  --account-name matiasportfolio01 \
  --static-website \
  --index-document index.html \
  --404-document 404.html

# Subir los archivos al contenedor $web
az storage blob upload-batch \
  --account-name matiasportfolio01 \
  --source . \
  --destination '$web'
```

## 💡 Conceptos aprendidos (AZ-900)

- **Resource Groups** como unidad lógica de agrupación y ciclo de vida.
- **Tipos de redundancia** de Storage: LRS, ZRS, GRS, GZRS.
- Diferencia entre almacenar archivos (blobs) y **servir contenido web** desde storage.
- Modelo de costos: se paga por almacenamiento y transferencia, sin costo de servidor.

## 🧹 Limpieza de recursos

Para evitar costos, los recursos se eliminan borrando el Resource Group completo:

```bash
az group delete --name rg-portfolio-web --yes
```

---

*Proyecto personal · Preparación certificación AZ-900 · 2026*
