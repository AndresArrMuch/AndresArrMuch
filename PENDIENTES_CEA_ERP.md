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

## REGLA BASE: el sistema debe cuadrar con el Excel del contador (Fika - EEFF - 2026)
Leido el 13/12/2026. Todo lo que se haga en el ERP debe seguir esta logica y cuadrar con ese archivo:
- Libro diario por grupos (Ventas, Compras, Bancos BCP PEN/USD, INT PEN, RHE, Planilla, Activo Fijo, Percepcion); cada asiento cuadra, cada mes cuadra.
- Ventas: D 121201 / H 401101 (IGV) / H 701101. Compras: D 60/63/65 segun gasto / D 401101 / H 421201.
- Compras de mercaderia: D 601101; al cierre D 201101 / H 611101 (variacion de existencias). La 611101 SI existe en el plan del contador.
- Costo de ventas: D 691111 / H 201101 (cuenta 691111, no 691101). Hoy el contador lo pone estimado (4,000,000) en el mes 13; el ERP deberia darlo real por venta.
- Activo fijo: vehiculo Chevrolet 334311 S/ 74,690.19 desde 16/08/2022, depreciacion 1,244.84/mes D 681422 / H 391331. ES REAL: no borrar AF001.
- Percepciones: D 401131 / H 421201. IR anual: D 881111 / H 401712. Pagos a cuenta 401712; ITAN 167201.
- Planilla: 621101/621201/621401/621501/621601/622103/622104/627101 contra 411101/403101/407105/401731.
- Bancos: 104101 BCP MN, 104102 BCP ME, 104107 Interbank MN, 103101/103103 en transito, ITF/comisiones 639101/673114.
- Estados: ESF y ER por anexos (A bancos, B CxC, C diversas, D inventario, E percepciones, G activo fijo, AA renta, BB tributos, CC remuneraciones, DD CxP).
- Errores vistos en el Excel: dif 0.26 ESF vs ER; #REF!/#VALUE! en ESF y CxC; DJ 136,356.08 vs ADJ 136,794.83; BB negativo -35,923.74; CxC ERP 338,110 vs 121201 542,029; hojas con titulo FLUMISA.

## 16/12/2026 - instalado en produccion
- Flete en la misma factura: linea "+ Flete / servicio", monto con IGV incluido, no afecta inventario, va a la 704101 (renombrar la cuenta en el plan).
- Ventas: Cotizaciones, Guias y Facturacion muestran ultimos 7 dias y paginas de 50 (barra arriba).
- Ventas: pestana "Mis clientes" / "Clientes por vendedor" con Excel (pedido de Francisco).
- Hecho: F060-000001 de FIKA anulada (no llego a SUNAT).
- Descartado por ahora: reloj de huellas ZKTeco LX14.
- Por ahora no: asiento de depreciacion D 681422 / H 391331.
- Esperando a Victor: nuevo nombre de la cuenta 704101 (servicios: alquiler y flete).

## 28/12/2026 - Pedidos de Victor (importaciones, costo de ventas y cuadre de CxC/CxP)
- HECHO (rama claude/importacion-llega-antes, instalado 28/12): Jesus recibe la importacion antes de costear (entra con el precio
  de la factura como costo provisional, "Llego - por costear"); Natalia costea despues y el kardex pasa al costo real.
  Excel "Costo de producto y asociados": P1 100x2, P2 200x4, P3 300x6 = 2,800 + gastos 600 -> costos 2.43 / 4.86 / 7.29.
- PENDIENTE (esperando a Victor): asiento de costo de ventas D 691101 / H 201101 en cada venta. Preguntas hechas:
  ventas antes de costear (ajuste), 201101 o 201111, CxP 421201, un asiento por venta o resumen mensual,
  metodo de costo (promedio ponderado o ultimo costo; hoy la venta usa el ultimo costo), fecha de inicio.
  Programarlo apagado por defecto y con fecha de inicio.
- PENDIENTE: en FIKA y FLUMISA el DETALLE de cuentas por cobrar y por pagar debe coincidir con la cuenta contable
  (121201/121202 y 42...). Reportes en Estados Financieros (CxC y CxP con diferencia). Revisar cuanto da hoy y
  encontrar los comprobantes que causan la diferencia.

## 29/12/2026 — Importaciones (instalado) y pendientes
Instalado: llega antes de costear; Jesus (almacen) crea la importacion con productos y PDF; "Guardar y dar ingreso al
almacen"; costo unitario a 2 decimales (Victor) con ajuste de redondeo a fin de mes
(scripts/ajuste_redondeo_importaciones.py --empresa <ruc> --periodo AAAA-MM, vista previa y --aplicar); limpieza de pruebas.
Pendiente Victor: cuenta del ajuste (611101?); costo de ventas (promedio/ultimo, por venta/mensual, venta antes de costear,
NC, nov-dic hacia atras, inventario inicial, productos con costo 0); precio de venta / margen; "BC boton" en estados financieros.
Ya hecho 28/12: A (5 asientos sep-oct FIKA). Falta aplicar B: BC20-000001 (segura).

## 29/12/2026 (noche) — Estados financieros y compras
Instalado: BC (Balance de comprobacion) por cuenta y mes, todas las cuentas usadas; Saldos iniciales (periodo 0) por año;
compras con IGV 18% o 10.5% (crear y editar). Rama claude/bc-desde-mes (BC solo desde el 14/08/2026, inicio del sistema):
lista para instalar.
Pendiente: Mily corrige F003-14822 TOCAS a 10.5% (base 292.13, IGV 30.67, total 322.80).
Pendiente Victor: cuenta para cuadrar el periodo 0 de 2027 (591101?); cargar periodo 0 2027 (CxC 275,992.68 del detalle);
121201 en el BC -173,568.97 vs CxC 275,992.68 = falta asiento de apertura de CxC 2026; confirmar que el BC empiece en agosto.
Sin confirmar: borrado de productos/proveedores PRUEBA; aplicar BC20-000001.

## 29/12/2026 — Toma de inventario microfibra (Jesus, ALMFIKA)
APLICADO 40x40 (15 codigos, scripts/corregir_stock_almacen.py, motivo "Toma de inventario 29/12 (Jesus)"); antes se recibio
TRF-00104 (400 peluche rojo NMIC...300CR Malvinas -> central, estaba en transito). Liso amarillo = NMIC25C01768PM4040225CY.
Pendiente: cuadros de 30x30, 45x72 (transformacion a trapeadores en Huachipa: cantidades y codigos), 50x80, 80x120, trapeadores;
cuadro del 11/12; tiendas Capon/Malvinas sin contar; asiento contable del ajuste (cuenta, con Victor); revisar cotizaciones
que descontaron stock (sales_quotation) y transferencias en transito.
