# 📦 EJERCICIO 1. DEPENDENCIAS

- `base_setup`
- `onboarding`
- `product`
- `analytic`
- `portal`
- `digest`

---

# ⚙️ EJERCICIO 2. CONFIGURACIÓN

![Captura desde 2026-11-18 14-29-42.png](fotos/Captura%20desde%202026-11-18%2014-29-42.png)

![Captura desde 2026-11-19 10-46-48.png](fotos/Captura%20desde%202026-11-19%2010-46-48.png)

![Captura desde 2026-11-19 10-52-19.png](fotos/Captura%20desde%202026-11-19%2010-52-19.png)

---

# 📥 EJERCICIO 3. IMPORTACIÓN



### Orden de carga

1. **Etiquetas de contacto.**

![img.png](fotos/img.png)

![img_2.png](fotos/img_2.png)

2. **Empresas y autónomos.**

![Captura desde 2026-11-24 09-43-53.png](fotos/Captura%20desde%202026-11-24%2009-43-53.png)


3. **Personas de contacto.**

![Captura desde 2026-11-24 11-29-24.png](../../Im%C3%A1genes/Capturas%20de%20pantalla/odoo%20malvado/Captura%20desde%202026-11-24%2011-29-24.png)

4. **Categorías de producto, con sus cuentas contables.**

![Captura desde 2026-11-24 12-39-19.png](../../Im%C3%A1genes/Capturas%20de%20pantalla/odoo%20malvado/Captura%20desde%202026-11-24%2012-39-19.png)

5. **Productos, con sus impuestos y proveedores.**

![img_1.png](fotos/img_1.png)

![img_3.png](fotos/img_3.png)

![img_4.png](fotos/img_4.png)

---

> ⚠️ **Errores y dificultades en la importación:** La importación ha sido una de las partes que más problemas me ha generado, ya que en las tablas, si no están tal y como a Odoo le gusta, va a saltar un error. También había apartados a los que era confuso asignarles un tipo de forma (etiqueta, IVA, nombre, etc.). Para poder solucionar estos problemas de importación, tuve que usar la base de datos de prueba para ver cómo eran sus entradas exportadas y cierta ayuda de la IA para dudas de errores o sobre el tipo de etiqueta que debería llevar cada apartado en las tablas.



# 🔢 EJERCICIO 4. NUMERACIÓN

![Captura desde 2026-11-30 10-06-08.png](fotos/Captura%20desde%202026-11-30%2010-06-08.png)

---

# 🧾 EJERCICIO 5. FACTURAS

![Captura desde 2026-11-30 10-15-28.png](../../Im%C3%A1genes/Capturas%20de%20pantalla/odoo%20malvado/Captura%20desde%202026-11-30%2010-15-28.png)

### Factura en PDF

![img_5.png](fotos/img_5.png)

### Equivalencia

![Captura desde 2026-12-01 12-41-35.png](fotos/Captura%20desde%202026-12-01%2012-41-35.png)

### Intracomunitaria

![img_6.png](fotos/img_6.png)

### Retención

![img_7.png](fotos/img_7.png)

---

# 📊 EJERCICIO 6. EXPORTACIÓN Y VERIFICACIÓN

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| **Clientes** | 8 | 8 | |
| **Proveedores** | 5 | 5 | |
| **Personas de contacto** | 12 | 12 | |
| **Productos** | 14 | 17 | Se crean 3 de manera automática, entradas para aduanas. |
| **Facturas emitidas** | 13 | 6 | 7; en la hoja hay una fila por cada producto aunque sean de la misma factura, pero Odoo lo que hace es juntarlas por factura. |
| **Facturas recibidas** | 8 | 5 | Sucede lo mismo que con las facturas emitidas. |

---

# 🧩 EJERCICIO 7. MÓDULO ADICIONAL

Yo elegí **Project** ya que es una aplicación muy útil, la cual permite llevar una organización del día a día de los trabajos que van sucediendo en la empresa; a su vez, también llevar un control del estado en que se encuentran y el tiempo que tarda en resolverse.

Desde **Aplicaciones** activaremos el módulo de **Proyectos** y tendremos que entrar dentro de **Ajustes** y activar la opción de **Etapas del proyecto**; esto nos permitirá ir marcando en qué estado está (pendiente, hecho, cancelado, etc.).

![Captura desde 2026-11-30 13-24-35.png](../../Im%C3%A1genes/Capturas%20de%20pantalla/odoo%20malvado/Captura%20desde%202026-11-30%2013-24-35.png)










