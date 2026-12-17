# Pruebas del módulo Citas (Guía 06)

Fecha: 09/12/2026 · Responsable: TU NOMBRE

| Caso | Resultado | Observación |
|------|-----------|-------------|
| CP01 | OK | Listado paginado y filtrado por la fecha de hoy (RF13) |
| CP02 | OK | Filtros combinables por estado y profesional verificados (RF13) |
| CP03 | OK | Búsqueda por apellido o DNI del paciente funcionando (RF13) |
| CP04 | OK | Médico ve solo sus citas, sin filtro de profesional ni botón Programar (RF13, RF03) |
| CP05 | OK | Errores de validación en español en los 5 campos al enviar vacío (RF10) |
| CP06 | OK | Rechaza fecha pasada con mensaje de fecha y hora futura (RN03) |
| CP07 | OK | Hora alterada por F12 (08:17) rechazada por no estar en la lista (RN02) |
| CP08 | OK | Profesional inactivo por F12 rechazado por regla de activo (RN04) |
| CP09 | OK | Cita válida guardada en Pendiente con duración de 30 minutos (RF10, RN02) |
| CP10 | OK | Cruce de horario del profesional rechazado correctamente (RF11) |
| CP11 | OK | Cruce de horario del paciente rechazado correctamente (RF11) |
| CP12 | OK | Turno contiguo permitido sin marcar cruce (RN02) |
| CP13 | OK | Tras cancelar la cita, el horario queda libre y permite reprogramar (RF11, RF12) |
| CP14 | OK | Cita pendiente confirmada; queda disponible solo Cancelar (RF12) |
| CP15 | OK | Cita confirmada cancelada; sin botones de acción posteriores (RF12) |
| CP16 | OK | Acceso a /citas/ID/edit de cita cancelada redirige con aviso (RN06) |
| CP17 | OK | Edición de cita pendiente sin cambios se guarda sin falso cruce (RF10) |
| CP18 | OK | Médico confirma cita propia sin ver botón Editar (RF12) |
| CP19 | OK | Médico al abrir cita de otro profesional recibe 403 con mensaje de agenda (RF03) |
| CP20 | OK | Médico al intentar abrir /citas/create recibe 403 (RF03) |
| CP21 | OK | Médico en /agenda (y con ?medico=3) ve su agenda con turnos libres y ocupados (RF13) |
| CP22 | OK | Recepción cambia profesional y fecha en /agenda; fines de semana libres (RF13) |
| CP23 | OK | Botón Programar en turno libre abre formulario con datos precargados (RF10) |
| CP24 | OK | Al desactivar profesional con citas y editar una suya, exige reasignar activo (RN04) |