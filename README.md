# Configuración de ConvertX con Docker

Conversor de archivos autohospedado que soporta más de 1000 formatos con interfaz web moderna.

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/convertx-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://ghcr.io/c4illin/convertx:latest)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/c4illin/convertx/blob/main/LICENSE)

## 📋 Descripción general

ConvertX es un conversor de archivos de código abierto y autohospedado que soporta más de 1000 formatos de archivo, incluyendo imágenes, documentos, vídeos, audio, modelos 3D y vectores. A diferencia de los servicios en línea (CloudConvert, Zamzar, etc.), ConvertX procesa todo localmente en tu servidor, garantizando total privacidad y control sobre tus datos.

## ✨ Características principales

- **Más de 1000 formatos soportados**: Imágenes, documentos, vídeo, audio, 3D, vectores y más
- **Interfaz web moderna**: UI intuitiva, responsive, con funcionalidad de arrastrar y soltar
- **Sistema de cuentas**: Autenticación JWT, múltiples usuarios, historial privado
- **Historial de conversiones**: Guarda un registro de todas las conversiones realizadas
- **Conversión por lotes**: Convierte múltiples archivos simultáneamente
- **Aceleración FFmpeg**: Aproximadamente 472 formatos de vídeo y audio mediante FFmpeg
- **Procesamiento de imágenes**: Más de 245 conversiones con ImageMagick y GraphicsMagick
- **Conversión de documentos**: 43+ formatos mediante Pandoc
- **Soporte 3D**: 77+ formatos 3D mediante Assimp
- **Vectorización de imágenes**: Potrace y VTracer para convertir imágenes raster a vector
- **Conversión de correos electrónicos**: Outlook MSG a EML y VCF a CSV
- **Código abierto**: Licencia MIT, auditoría transparente

## 📋 Requisitos del sistema

- Docker instalado
- 2+ GB de RAM mínima para conversiones concurrentes
- 10+ GB de espacio en disco para caché y procesamiento
- Puerto 3000 disponible
- CPU: Mejor rendimiento con múltiples núcleos (aceleración en FFmpeg)
- Opcional: GPU para aceleración de vídeo

> ⚠️ **Nota importante**: La imagen de Docker es grande (~2 GB) porque incluye todos los conversores (FFmpeg, ImageMagick, Pandoc, etc.). La primera descarga puede llevar algún tiempo.

## 🐳 Instalación

### Opción 1: Ejecutar con Docker Run (30 segundos)

```bash
docker run -d \
  --name convertx \
  -p 3000:3000 \
  -v ./convertx-data:/app/data \
  ghcr.io/c4illin/convertx:latest
```

### Opción 2: Docker Compose (Recomendado)

```yaml
version: '3.8'

services:
  convertx:
    image: ghcr.io/c4illin/convertx:latest
    container_name: convertx
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./convertx-data:/app/data
    environment:
      - JWT_SECRET=tu_secreto_aqui  # Cambiar por un valor seguro y aleatorio
      - ACCOUNT_REGISTRATION=false
      - ALLOW_UNAUTHENTICATED=false

volumes:
  convertx-data:
```

Luego ejecutar:
```bash
docker compose up -d
```

## ⚙️ Configuración

### Variables de entorno principales

| Variable | Valor por defecto | Descripción |
|----------|-------------------|-------------|
| `JWT_SECRET` | `una-ca…7890` | Secreto para firmar tokens JWT (debe ser cambiado por un valor seguro y aleatorio) |
| `ACCOUNT_REGISTRATION` | `false` | Permitir el registro de nuevos usuarios |
| `ALLOW_UNAUTHENTICATED` | `false` | Permitir acceso sin autenticación (solo para localhost) |
| `HTTP_ALLOWED` | `false` | Permitir acceso HTTP (debe ser false cuando se accede mediante HTTPS) |
| `HIDE_HISTORY` | `false` | Ocultar el historial de conversiones |

### Configuración FFmpeg (aceleración de vídeo)

```env
FFMPEG_INPUT_ARGS=-hwaccel vaapi
FFMPEG_OUTPUT_ARGS=-preset veryfast
```

### Límite de procesamiento

```env
MAX_CONVERT_PROCESS=4
```

## 🚀 Primeros pasos

1. **Crear el primer usuario (administrador)**
   - Abre `http://localhost:3000` en tu navegador
   - Haz clic en "Sign up" o "Register"
   - El primer usuario registrado se convierte automáticamente en administrador
   - Completa el formulario y crea tu cuenta

2. **Convertir tu primer archivo**
   - Inicia sesión con tu cuenta de administrador
   - Haz clic en "Convert" o arrastra un archivo
   - Selecciona el archivo a convertir
   - Elige el formato de destino
   - Haz clic en "Convert"
   - Descarga el archivo convertido

3. **Crear usuarios adicionales**
   - Si `ACCOUNT_REGISTRATION=false`, solo el administrador puede crear usuarios
   - Ve a Settings → Users (si tienes acceso de administrador)
   - Crea un nuevo usuario con email y contraseña
   - El usuario podrá ver su historial privado

4. **Explorar el historial**
   - Haz clic en "History"
   - Verás todas tus conversiones anteriores
   - Puedes descargar conversiones repetidas sin reprocesar
   - Opción para eliminar registros si `HIDE_HISTORY=false`

## 💡 Casos de uso

- **Conversión masiva**: Convierte 100+ imágenes a WEBP para optimización web
- **Procesamiento de vídeo**: Comprime vídeos, cambia códec, bitrate o resolución
- **Edición de documentos**: PDF a Word, Markdown a PDF, EPUB a PDF, etc.
- **Trabajo con 3D**: GLTF a FBX, STL para impresión 3D, etc.
- **Datos sensibles**: Convierte documentos confidenciales sin subirlos a Internet
- **Serverless/API**: Usa ConvertX como backend de conversión para otras aplicaciones
- **Automatización**: Scripts que convierten automáticamente archivos entrantes

## 🔒 HTTPS con Caddy (acceso remoto seguro)

### Configuración Caddyfile

```caddy
convertx.tudominio.com {
    reverse_proxy localhost:3000
}
```

> **Importante**: Habilitar HTTP para HTTPS  
> Si accedes mediante HTTPS (con Caddy), deja `HTTP_ALLOWED=false` (valor por defecto). ConvertX detectará automáticamente HTTPS y permitirá el inicio de sesión.

### Acceso remoto seguro

1. Configura Caddy con tu dominio
2. HTTPS se habilita automáticamente con Let's Encrypt
3. Accede desde cualquier lugar: `https://convertx.tudominio.com`
4. Inicia sesión y usa normalmente

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f convertx
```

### Acceder al contenedor
```bash
docker exec -it convertx bash
```

### Arreglar permisos de archivos
```bash
sudo chown -R $USER:$USER ./convertx-data
```

### Limpiar caché de conversiones antiguas
```bash
docker exec convertx rm -rf /app/data/cache/*
```

### Respaldo de configuración e historial
```bash
docker run --rm \
  -v convertx-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/convertx-backup-$(date +%Y%m%d).tar.gz -C /data .
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar el servicio
```bash
docker compose restart convertx
```

## 📝 Licencia

Este proyecto se basa en [ConvertX](https://github.com/c4illin/convertx) que está licenciado bajo la [Licencia MIT](https://github.com/c4illin/convertx/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [cómo instalar ConvertX en Docker](https://genbyte.blogspot.com/2026/05/como-instalar-convertx-en-docker.html)