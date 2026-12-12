# Pendientes CEA ERP (anotado 12/12/2026)

1. **Conciliación bancaria**: la validación debe ser exactamente igual a lo que está en el banco:
   **fecha + monto + número de operación** (los tres deben coincidir).
   - Hoy: N° de operación + monto + misma fecha (ya instalado el 01/12); ADUA acepta hasta S/ 1.00 por redondeo.
   - Revisar: quitar la tolerancia de ADUA? revisar también la búsqueda por movimientos de banco y pagos registrados.

2. **Módulo Estados Financieros**:
   - **Cuentas por cobrar** (detalle / cuadre con la cuenta 12).
   - **Inventarios** (cuadre con la cuenta 20), **por código** de producto.

3. **Alerta de costeo de importaciones**: avisar para costear la importación (DUA, flete, seguro, etc.)
   **antes de que la mercadería llegue al almacén**.

Contexto de la revisión de EEFF (12/12/2026): la partida doble cuadra todos los meses en FIKA y FLUMISA,
pero falta asiento de apertura, el pasivo de FIKA sale negativo desde octubre y parece no registrarse el costo de ventas.
Script: `backend/scripts/auditoria_estados_financieros.py`.
