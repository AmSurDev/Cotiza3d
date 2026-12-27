# Cotiza3D

Calculadora de costos y generador de presupuestos para impresión 3D (**FDM** y **Resina SLA/MSLA**), desarrollada como PWA y empaquetada para Android por **AmSurDev**.

🔗 **App online (GitHub Pages):** https://AmSurDev.github.io/Cotiza3d/  
🔒 **Política de privacidad:** https://AmSurDev.github.io/Cotiza3d/privacidad.html

---

## Características principales

- **Dos tecnologías en una misma calculadora:**
  - **Filamento (FDM):** costo por gramo, tiempo de impresión, consumo eléctrico, desgaste de impresora y módulo opcional de **purgado / torre de limpieza multicolor** (carga directa o cálculo por cambios).
  - **Resina (SLA/MSLA):** costo por ml, lavado IPA/guantes, desgaste de FEP/LCD y energía.
- **Presupuesto comercial y financiero:**
  - Margen de ganancia ajustable sobre costo.
  - **Descuentos por cantidad** por tramos (con opción de descuento manual).
  - **Seña / anticipo (monto fijo)** descontado automáticamente para calcular el **saldo a pagar** (sin afectar la ganancia neta).
  - Selector de moneda (`$`, `US$`, `€`).
- **Clientes e historial local:**
  - Autocompletado de clientes guardados y búsqueda por cliente, fecha o trabajo.
  - Exportación e importación de base de datos en **JSON**.
  - Accesos rápidos de **Llamar (`tel:`)** y **WhatsApp (`wa.me`)** con presupuesto formateado.
- **Exportación:**
  - Copiar desglose listo para WhatsApp.
  - Vista imprimible **PDF** con datos del emisor, cliente, seña, saldo a pagar, aviso orientativo y atribución **Cotiza3D · Desarrollado por AmSurDev**.
- **PWA / Offline:**
  - Service Worker (`sw.js`) y `manifest.json` para instalación y uso sin conexión.

---

## Estructura del repositorio

- `index.html` — Aplicación completa (interfaz, cálculo, base local, WhatsApp y vista PDF).
- `manifest.json` — Configuración PWA (íconos, alcance, modo standalone).
- `sw.js` — Caché offline (recordá incrementar la versión de caché al actualizar `index.html`).
- `privacidad.html` — Política de privacidad de la aplicación.
- `icon-192.png` / `icon-512.png` — Íconos de la app.

---

## Privacidad y almacenamiento

Todos los datos (emisor, clientes, presupuestos y preferencias) se almacenan **exclusivamente en el navegador/dispositivo del usuario** mediante `localStorage`. No requiere servidor propio ni envía información a bases externas.

---

## Aviso

Los presupuestos generados son orientativos y no tienen validez fiscal ni legal (no constituyen factura).

---

**Desarrollado por AmSurDev**
