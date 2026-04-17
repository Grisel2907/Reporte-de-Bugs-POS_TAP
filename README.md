# Reporte de Bugs – POS_TAP

## 6 Bugs Principales

### `gastos_view.py`

**Bug 1 — Import incorrecto de iconos**
- **Tipo:** Flujo del framework
- **Qué lo causaba:** `Icons.SAVE` desde un import incorrecto `from flet.controls.material.icons import Icons`
- **Cómo se solucionó:** Se eliminó el import y se cambió a `ft.Icons.SAVE`

**Bug 2 — Monto pasado como string en lugar de float**
- **Tipo:** Lógica / tipo de dato
- **Qué lo causaba:** Se pasaba `self.input_monto.value` (string) al `data_manager` en lugar de `monto` (float ya convertido)
- **Cómo se solucionó:** Se cambió a `self.dm.registrar_gasto(self.input_concepto.value, monto)`

---

### `dashboard_view.py`

**Bug 3 — Ganancia calculada al revés**
- **Tipo:** Lógica
- **Qué lo causaba:** La fórmula `data['gastos_hoy'] - data['ventas_hoy']` producía un valor negativo cuando hay más ventas que gastos
- **Cómo se solucionó:** Se invirtió la operación a `data['ventas_hoy'] - data['gastos_hoy']`

**Bug 4 — Ancho de barras sin escalar**
- **Tipo:** Lógica / visual
- **Qué lo causaba:** `width=cant` usaba la cantidad directamente como píxeles; con valores pequeños las barras eran invisibles y con valores grandes se salían de la pantalla
- **Cómo se solucionó:** Se aplicó escala proporcional: `width=max(4, int((cant / max_cant) * 220))`

---

### `historial_view.py`

**Bug 5 — Productos mostrados como diccionario crudo**
- **Tipo:** Lógica / visual
- **Qué lo causaba:** `detalle = str(productos)` mostraba en pantalla algo como `{'Taco': 2, 'Agua': 1}` en lugar de un formato legible
- **Cómo se solucionó:** Se formateó correctamente con `detalle = ", ".join(f"{c}x {p}" for p, c in productos.items())`

**Bug 6 — `_recargar()` usa variable local en lugar de `self.lista`**
- **Tipo:** POO / lógica
- **Qué lo causaba:** Dentro de `_recargar()` se asignaba `lista = self.dm.get_historial_hoy()`, una lista de Python normal sin atributo `.controls`, lo que tronaba al ejecutar. Además el botón llamaba a `_recargar()` en lugar del método correcto
- **Cómo se solucionó:** Se eliminó `_recargar()` y el botón se conectó directamente a `self._cargar_historial()`

---

## Bugs Adicionales encontrados

**Bug extra A — Import incorrecto de iconos**
- **Archivos:** `gastos_view.py`, `dashboard_view.py`, `historial_view.py`
- **Tipo:** Flujo del framework
- **Qué lo causaba:** `from flet.controls.material.icons import Icons` no es válido en la versión actual de Flet
- **Cómo se solucionó:** Se eliminó el import y se usó `ft.Icons.*` directamente en los 3 archivos

**Bug extra B — `horizontal_alignment="center"` con string**
- **Archivos:** `gastos_view.py`, `dashboard_view.py`
- **Tipo:** Tipo de dato
- **Qué lo causaba:** Flet espera el enum `ft.CrossAxisAlignment.CENTER`, no un string literal
- **Cómo se solucionó:** Se cambió a `horizontal_alignment=ft.CrossAxisAlignment.CENTER`

**Bug extra C — `vertical_alignment="center"` con string**
- **Archivo:** `historial_view.py`
- **Tipo:** Tipo de dato
- **Qué lo causaba:** Igual que el anterior pero en `ft.Row`, Flet espera el enum en lugar de un string
- **Cómo se solucionó:** Se cambió a `vertical_alignment=ft.CrossAxisAlignment.CENTER`
