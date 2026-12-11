# Sistema de Préstamos y Cobro de Mora (`FrmPrestamos`)

## Datos del estudiante
- **Nombre:** Raydelin Alexander Mateo Lorenzo
- **Matrícula:** 2025-1401
- **Carrera:** Ingeniería en Ciberseguridad
- **Universidad:** Universidad Central del Este (UCE)
- **Asignatura / Proyecto:** Práctica en C# Windows Forms (`FrmPrestamos`)

---

## Descripción
Aplicación de escritorio en **C# (Windows Forms)** desarrollada en un solo formulario (`FrmPrestamos`) para registrar préstamos de libros, calcular la fecha límite, validar entradas con `ErrorProvider`, controlar devoluciones y acumular la mora cobrada.

## Reglas implementadas
- **Fecha límite:** `Fecha del préstamo + Días de préstamo` (`1` a `15` días).
- **Mora:** `RD$25` por cada día de retraso después de la fecha límite.
- **Acumulador:** suma el total de mora cobrada en la sesión (`totalMoraCobrada`).

## Controles y eventos principales
- **Controles:** `TextBox` (`txtEstudiante`, `txtCodigo`, `txtTitulo`, `txtDias`), `DateTimePicker` (`dtpPrestamo`, `dtpDevolucion`), `Label` de resultados (`lblFechaLimite`, `lblRetraso`, `lblMora`, `lblTotalMora`), `Button` (`btnPrestar`, `btnDevolver`, `btnSalir`) y `ErrorProvider` (`errorProvider1`).
- **Prestar:** valida los campos, calcula y muestra la fecha límite, bloquea los datos del préstamo y notifica el registro.
- **Devolver:** verifica que exista un préstamo activo, valida que la fecha de devolución no sea anterior a la del préstamo, calcula días de retraso y mora, alerta si hay retraso, pide confirmación (`Sí/No`), acumula la mora, muestra el detalle y desbloquea los campos.
- **Salir:** solicita confirmación (`Sí/No`) antes de cerrar el formulario.

## Validaciones y alertas (`MessageBox`)
- **`txtEstudiante`:** error si está vacío o contiene números o símbolos.
- **`txtCodigo`:** error si no tiene exactamente 4 dígitos.
- **`txtTitulo`:** error si está vacío.
- **`txtDias`:** error si no es un número entero entre 1 y 15.
- **`dtpDevolucion`:** error si es anterior a la fecha del préstamo.
- **Alertas (`MessageBox`):**
  - **Error:** campos inválidos o fecha de devolución inválida.
  - **Advertencia (`Warning`):** intentar devolver sin préstamo registrado o entregar con retraso.
  - **Pregunta (`Question`):** confirmar devolución o confirmar salida.
  - **Información (`Information`):** mostrar días de retraso, mora a pagar y registro.

## Capturas de pantalla
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/36f34cea-5c24-49e5-b7bd-99e8a9162610" />
