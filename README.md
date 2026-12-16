<div align="center">
  <h1>🛠️ Buscador Rápido de Catálogo Truper & Etiquetado</h1>
  <p><strong>Consulta instantánea de precios netos, existencias de empaque, datos fiscales CFDI 4.0 e impresión de etiquetas de anaquel.</strong></p>

  <p>
    <a href="https://catalogo.chaksaay.com.mx"><img src="https://img.shields.io/badge/Demo_en_Vivo-catalogo.chaksaay.com.mx-FF6600?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Demo en Vivo"></a>
    <img src="https://img.shields.io/badge/Cat%C3%A1logo-+15%2C800_Art%C3%ADculos-10B981?style=for-the-badge" alt="Catálogo">
    <img src="https://img.shields.io/badge/Indexado-O(1)_Instant%C3%A1neo-3B82F6?style=for-the-badge" alt="Indexado O(1)">
    <img src="https://img.shields.io/badge/Licencia-GPL--3.0-64748B?style=for-the-badge" alt="Licencia">
  </p>
</div>

---

## 📋 Descripción General

Herramienta web ligera, autónoma y optimizada para mostrador, almacén y dispositivos móviles. Descarga e indexa automáticamente el archivo oficial `catalogo.csv` directamente desde el repositorio, permitiendo localizar cualquier artículo de las marcas **Truper, Pretul, Volteck, Foset, Hermex, Fiero, Klintek y Expert** en milisegundos.

---

## ✨ Características Principales

* ⚡ **Búsqueda Indexada $O(1)$ e Híbrida:**
  * Coincidencia exacta inmediata al escanear códigos de barras **EAN-13** o escribir el **Código** o **Clave** (ideal para pistolas escáner USB/Bluetooth).
  * Búsqueda parcial multicriterio con *debounce* de `80 ms` por descripción, marca o familia.
* 💰 **Matriz Completa de Precios (Netos con IVA y Sin IVA):**
  * Visualización destacada del **Precio Público** con selector rápido global entre **Con IVA** y **Sin IVA**.
  * Desglose comparativo de niveles: **Medio Mayoreo**, **Mayoreo**, **Distribuidor** y **Precio Mínimo de Venta** autorizado.
  * **Calculadora automática por empaque** (total neto por Caja Interior y Caja Master).
* 📦 **Logística y Datos Fiscales SAT (CFDI 4.0):**
  * Muestra cantidades por **Caja Interior** y **Caja Master**, peso unitario ($\text{Kg}$), volumen ($\text{cm}^3$) y código de margen de mercado.
  * Incluye **Clave de Producto/Servicio SAT** y descripción oficial con copiado en un clic para facturación electrónica.
* 🏷️ **Código de Barras en Pantalla e Impresión de Etiquetas:**
  * Genera automáticamente el código de barras **EAN-13** o **CODE128** escaneable directamente desde la pantalla del celular, tablet o monitor.
  * **Vista Previa de Etiqueta de Anaquel** lista para imprimir mediante `@media print`.
* 🕒 **Historial Reciente y Exportación:**
  * Guarda los últimos **15 productos consultados** en el navegador para volver a abrirlos al instante.
  * Permite exportar el historial de consulta a un archivo `.csv` listo para impresión masiva de etiquetas.
* 🔄 **Sincronización Automática sin Caché Vieja:**
  * Al abrirse, lee `./catalogo.csv` evitando archivos obsoletos en caché y cuenta con botón **Actualizar Catálogo** para sincronizar cambios al instante.

---

## ⌨️ Atajos de Teclado

| Tecla | Acción |
| :--- | :--- |
| `/` o `F2` | Enfoca y selecciona automáticamente la barra de búsqueda |
| `Enter` | Selecciona el primer resultado coincidente y prepara el campo para el siguiente escaneo |
| `Esc` | Limpia la búsqueda actual o cierra las ventanas modales abiertas |

---

## 🚀 Arquitectura y Despliegue

El proyecto está construido en un único archivo `index.html` sin dependencias de servidor *backend*:

* **Interfaz:** HTML5 + Tailwind CSS (modo oscuro nativo de alto contraste).
* **Procesamiento de datos:** SheetJS (`xlsx.full.min.js`) con detección automática de codificación `UTF-8` / `Windows-1252` (Latin1) para conservar acentos en español y limpieza de formatos decimales en códigos EAN.
* **Códigos de barras:** JsBarcode (`EAN13` / `CODE128`).

### Cómo actualizar precios
1. Descarga el archivo actualizado desde el portal oficial de distribuidores de Truper en formato `.csv`.
2. Reemplaza el archivo `catalogo.csv` en la raíz de este repositorio (conservando el nombre exacto en minúsculas).
3. Espera ~1 minuto a que GitHub Pages publique el cambio y pulsa **Actualizar Catálogo** en la barra superior de la aplicación.

---

## 🏢 Créditos

Desarrollado e implementado para la operación comercial y logística de:

* **CHAK SAAY Ferromateriales** — [www.chaksaay.com.mx](https://www.chaksaay.com.mx)
* **Buscador en línea:** [catalogo.chaksaay.com.mx](https://catalogo.chaksaay.com.mx)
* **Repositorio:** [@ZEENKEY](https://github.com/ZEENKEY)
