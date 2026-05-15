# 📦 Sistema de Gestión de Inventario Automatizado

Solución de automatización empresarial desarrollada con **Google Apps Script** y **Google Sheets** para la gestión eficiente de stock, generación automatizada de códigos QR y alertas de inventario.

## 🚀 Características
- **Menú Personalizado:** Integración de un menú nativo en Google Sheets (`🚀 Gestión Pro`).
- **Generación de QR Dinámica:** Creación automática de códigos QR mediante integración con API externa al registrar un producto.
- **Alertas Automatizadas:** Sistema de escaneo de stock que envía notificaciones por correo electrónico cuando el inventario es crítico.

### 📺 Demostración de Funcionamiento
  https://github.com/user-attachments/assets/8200e71e-c558-4d87-9def-f3285adc4270

## 🛠️ Tecnologías Utilizadas
- Google Apps Script (JavaScript)
- Google Sheets API
- QuickChart QR API (u otra que hayas usado)

## 📋 Cómo Implementarlo
1. Crea una copia de una hoja de cálculo en Google Sheets con las columnas: `ID`, `Producto`, `Stock`, `Precio`, `QR`.
2. Ve a *Extensiones > Apps Script*.
3. Copia el código de `codigo.js` de este repositorio y pégalo allí.
4. Guarda y recarga la hoja de cálculo para ver el nuevo menú.

🚀 [¡Haz clic aquí para crear una copia de la plantilla y probar la automatización en tu cuenta!](https://docs.google.com/spreadsheets/d/1Qdcqs6KuxALIEBXDNpelBM78kWETrAKufQqBgfXOK0s/copy)
