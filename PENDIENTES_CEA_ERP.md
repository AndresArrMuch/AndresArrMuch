# Pendientes CEA ERP (anotado 12/12/2026)

1. **Conciliación bancaria**: la validación debe ser exactamente igual a lo que está en el banco:
   **fecha + monto + número de operación** (los tres deben coincidir).
   - Hoy: N° de operación + monto + misma fecha (ya instalado el 01/12); ADUA acepta hasta S/ 1.00 por redondeo.
   - Revisar: quitar la tolerancia de ADUA? revisar también la búsqueda por movimientos de banco y pagos registrados.

2. **Módulo Estados Financieros** — HECHO 13/12/2026 (rama claude/revision-eeff): pestañas Inventarios y Cuentas por cobrar:
   - **Cuentas por cobrar** (detalle / cuadre con la cuenta 12).
   - **Inventarios** (cuadre con la cuenta 20), **por código** de producto.

3. **Módulo NUEVO aparte (Víctor): "Importaciones"** (nombre del módulo: solo "Importaciones") — costeo con prorrateo de gastos, Esperando/Llegó y alerta: avisar para costear la importación (DUA, flete, seguro, etc.)
   **antes de que la mercadería llegue al almacén**.

Contexto de la revisión de EEFF (12/12/2026): la partida doble cuadra todos los meses en FIKA y FLUMISA,
pero falta asiento de apertura, el pasivo de FIKA sale negativo desde octubre y parece no registrarse el costo de ventas.
Script: `backend/scripts/auditoria_estados_financieros.py`.

## Ejemplo de Víctor (Excel, 13/12/2026) — flujo completo de importación
- Compra extranjera Proveedor A: Paño 1 100 und US$ 100, Paño 2 1000 und US$ 2,000, Paño 3 2000 und US$ 6,000; TC 3.5 → S/ 350 / 7,000 / 21,000 = 28,350.
- Gastos locales: transporte (Prov. B) 5,000 y trámite administrativo (Prov. C) 8,000, prorrateados por % del valor en soles (1% / 25% / 74%).
- Costo final: Paño 1 510.49 (5.10 c/u), Paño 2 10,209.88 (10.21), Paño 3 30,629.63 (15.31) = 41,350.
- Asientos: cada compra D 201101 / H 421201 (28,350 + 5,000 + 8,000 = 41,350). (En el Excel el Haber del transporte dice 50,000: error de tipeo, es 5,000.)
- Almacenero ve "Esperando esos productos" → "Llegó"; Mily costea antes de que llegue.
- Venta Paño 1 100 und × 10 = 1,000: D 121201 / H 701101 (ejemplo sin IGV).
- **Asiento automático de costo de ventas** al vender: D 691101 / H 201101 510.49.
- Inventario restante (Paño 2 + Paño 3) = 40,839.51 = saldo de 201101: "siempre coincide con la cuenta 201101".
- Hoy el kardex ya valoriza (costo promedio en los movimientos), pero NO se genera el asiento de costo de ventas ni existe el costeo con prorrateo de gastos.

## 15/12/2026 - Importaciones y Activos fijos -> Compras (rama claude/importaciones, f98813e)
- Importaciones: las facturas (exterior y gastos) se escriben ahi; al Registrar pasan a Compras -> CxP -> Libro diario (costo a 201101), con documento. Sin 611101.
- Activos fijos: la factura del activo pasa a Compras con la cuenta 33... elegida del plan; activos antiguos sin factura.
- Limpieza: scripts/limpiar_pruebas.py --importaciones --activos AF001,AF-002 (vista previa, luego --aplicar --usuario).
- Pendiente: asiento automatico de costo de ventas (691101 / 201101) que pidio Victor.
