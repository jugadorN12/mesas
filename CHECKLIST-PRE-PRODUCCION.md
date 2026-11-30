# Checklist Pre-Producción — Mesas Cubano Bar

> **Regla de uso:** Antes de ejecutar `firebase deploy --only hosting`, revisar **todos** los puntos de este documento cada vez que se modifique el código, los estilos o las imágenes. Si algún punto falla, **no se sube a producción** hasta corregirlo.

---

## 1. Colores y estados de los botones de mesas
Verificar en **MAIN STAGE (Salón)** y en **TERRACE SOUL (Terraza)** que cada estado muestre su color correcto y no pise a otro:

### Vista Pública (`cubano-bar-mesas.html`)
- [ ] **Libre:** Verde (esmeralda con perspectiva 3D en Terraza).
- [ ] **En disputa / Pendiente / Comprobante subido:** Amarillo / Ámbar.
- [ ] **Vendida / Aprobada / Ocupada / Ingresada / Cortesía:** Rojo (en vista pública el cliente ve la mesa ocupada).
- [ ] **Botón `RESERVAR` de ULTRA VIP:** Visible solo en Salón; oculto en Terraza.

### Boletería (`boleteria.html`) y Admin (`admin.html`)
- [ ] **Libre:** Verde.
- [ ] **En disputa / Pendiente:** Amarillo / Ámbar.
- [ ] **Vendida (`approved`):** Rojo.
- [ ] **Dentro (`ingresada`):** **Azul** (verificar especialmente en `.terraza-btn.ingresada` que no quede rojo).
- [ ] **Cortesía (`cortesia`):** Violeta.
- [ ] **Cortesía Dentro (`cortesia-ingresada`):** Azul con borde/brillo violeta.

---

## 2. Mapas, botones y sectores
- [ ] **Salón (Main Stage):** Todas las mesas (`1` a `20`, `B`, `C`, `D` y `ULTRA VIP`) alineadas y clickeables.
- [ ] **Terraza (Terrace Soul):** Todas las mesas (`1` a `19`, `A`, `B`, `C`, `D`, `E`) centradas sobre el plano, manteniendo el tamaño y perspectiva 3D (`scaleY(0.79)`).
- [ ] **Transparencia:** El mapa de terraza mantiene sus esquinas exteriores transparentes cuando se cambia el fondo.
- [ ] **Cambio de sector:** Al cambiar entre **MAIN STAGE** y **TERRACE SOUL** (o modos `Solo Salón`, `Solo Terraza`, `Ambos`), se actualizan correctamente el plano, las mesas, la leyenda, los logos y el fondo.

---

## 3. Fechas independientes (Fecha 1 y Fecha 2)
- [ ] **Fecha 1** lee y escribe únicamente en `reservas` y `config/ultraVip`.
- [ ] **Fecha 2** lee y escribe únicamente en `reservas_fecha2` y `config/ultraVip_fecha2`.
- [ ] Al cambiar de **Fecha 1** a **Fecha 2** en Público, Admin y Boletería, cambian los estados de las mesas, los títulos, las fechas y los fondos/logos de terraza sin mezclarse.
- [ ] **Boletería:** Verificar que el cambio automático de turno/fecha funcione y cargue la colección correcta.

---

## 4. Fondos, logos y soporte de video
- [ ] Si la URL es **imagen** (`.jpg`, `.png`, `.webp`), se muestra normalmente como imagen.
- [ ] Si la URL es **video** (`.mp4`, `.webm`, `.mov`, `/video/upload/`), se reproduce automáticamente en bucle, sin sonido (`muted`) y en línea (`playsinline`), sin tapar botones ni mesas.
- [ ] Al quitar o cambiar un fondo/logo en Admin, el cambio se refleja en la vista previa del panel y en el mapa en tiempo real.
- [ ] El logo superior, la fecha (`terraceDateBadge`) y el logo inferior de Terraza se muestran/ocultan correctamente según la configuración.

---

## 5. Funciones críticas (Reservas, Admin y Boletería)
- [ ] **Público:** Tocar mesa libre -> abrir modal -> completar datos -> crear disputa/reserva funciona sin errores y evita doble envío al tocar dos veces.
- [ ] **Admin:** Aprobar, rechazar, liberar mesa, asignar cortesía, editar precios/promos y guardar textos/fechas funciona correctamente.
- [ ] **Boletería:** Cobrar en puerta, marcar mesa como **Dentro** (`ingresada`), registrar cortesía y ver movimientos de caja funciona sin errores.
- [ ] **Aislamiento:** Los cambios en Cubano Bar no rompieron ni modificaron **Joseo** (`joseo.html`, `joseo-admin.html`) ni sus colecciones.

---

## 6. Verificación técnica obligatoria antes de desplegar
- [ ] **Sin errores de sintaxis:** Ejecutar validación de Node.js sobre los `<script>` de cada `.html` modificado y sobre `sw.js`:
  ```powershell
  node -c sw.js
  ```
- [ ] **Caché actualizada:**
  - Si se modificó algún HTML, CSS, JS o imagen cacheada, incrementar `CACHE_NAME` en `sw.js` (ej.: `mesas-v19` -> `mesas-v20`).
  - Si se reemplazó una imagen (como `terraza_cubano.png`), actualizar su parámetro `?v=...`.
- [ ] **Consola limpia:** Probar en navegador (PC y vista móvil) verificando que no haya errores en la consola (`F12`).
- [ ] **Respaldo en GitHub:** Hacer `git commit` y `git push origin main` antes o junto con `firebase deploy --only hosting`.
