<img src="logo.png" alt="AISuperM" width="96" align="right">

# AISuperM

App de demostración para ordenadores móviles Zebra, hecha con el Zebra AI Data Capture SDK 4.1.3.

**[Descargar AISuperM v2.0 (APK, 1,4 GB)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/AISuperM-v2.0.apk)** · [Todas las versiones](https://github.com/miguelslacourt/AISuperM-releases/releases)

## Módulos

- Crear lista digital y explorar tienda
- Captura OCR
- Verificación de productos por códigos
- Verificación de precios en estantería
- Verificación producto + etiqueta
- Entrega de paquetes
- Escudo de privacidad
- Picking por QR

## Recursos para la demo

| Archivo | Para qué sirve |
|---|---|
| [Activar la licencia (PDF)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/Activating.License.With.ZLicense.Manager.And.StageNow.pdf) | Activar con ZLicense Manager y StageNow la licencia del modelo de prueba de entrega (módulo Entrega de paquetes) |
| [Certificado de la app (PEM)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/APP_CERTIFICATE.PEM) | Certificado de firma del APK, que StageNow necesita para autorizar la app |
| [Códigos de la demo (PDF)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/Codigos.AI.SUPER.pdf) | Códigos EAN-13 y QR de los 24 productos ficticios del supermercado «Main Demo» |
| [Imagen de estantería (PNG)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/DEMO_Shelf.png) | Estantería con 24 productos y marcas ficticios (4 etiquetas erróneas a propósito), para leer desde un monitor |
| [Etiquetas de picking 4×6 (PDF)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/QR-Picking-Labels-4x6.pdf) | Las 30 etiquetas QR para imprimir |
| [Etiquetas de picking en pantalla (PNG)](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/QR-Picking-Labels-Screen.png) | Las 30 etiquetas en una sola imagen, para leerlas en un monitor |

## Requisitos

- Dispositivo Zebra con Android 13 o superior. Probado en el EM45.
- Para Entrega de paquetes, la licencia del modelo activada (ver el PDF de activación).
- Al menos 3 GB libres para descargar e instalar.
- Conexión a internet: el catálogo de productos se carga desde la nube.

## Instalación

**En el dispositivo:** descarga el APK, ábrelo y, si Android lo pide, permite instalar aplicaciones de esa fuente.

**Desde un PC con adb:**

```
adb install -r AISuperM-v2.0.apk
```

La v2.0 se instala encima de la v1.1 sin desinstalarla. Tiene la misma firma, así que el certificado sigue siendo válido.

Es una versión de demostración: no está en Google Play.

---

## English

Demo app for Zebra mobile computers, built with the Zebra AI Data Capture SDK 4.1.3. [Download the APK](https://github.com/miguelslacourt/AISuperM-releases/releases/download/v2.0/AISuperM-v2.0.apk) (1.4 GB).

Requires a Zebra device running Android 13 or later (tested on the EM45), at least 3 GB of free space and an internet connection. Package delivery also needs its model license, activated with ZLicense Manager and StageNow (see the activation PDF). Install it by opening the APK on the device, or with `adb install -r AISuperM-v2.0.apk`. It installs over v1.1 and keeps the same signing certificate. The demo resources above include the license guide, the certificate, barcodes, a shelf image and the QR picking labels. The app is in Spanish, English and French.
