<h1 align="center">SIGISP</h1>
<p align="center"><b>Sistema de gestión para proveedores de internet (ISP y WISP)</b><br>
<a href="https://lencatech.com/sigisp/">lencatech.com/sigisp</a> · un producto de <a href="https://github.com/lencatech">LencaTech</a></p>

> Este repositorio es una vitrina del producto. El código fuente es privado.

Clientes, planes, cobranza y red en un solo lugar, con corte y reconexión automáticos en los routers MikroTik. Está en operación diaria en un ISP hondureño.

## Funciones

- **Facturación y cobranza:** facturas, pagos, caja con apertura y cierre de turno, gastos, notas de cobro, cartera y alertas.
- **Corte y reconexión automáticos:** los clientes morosos se cortan solos en el router y se reconectan al pagar. Mientras tanto ven un portal de aviso con su deuda y dónde pagar.
- **Red MikroTik y fibra:** nodos, routers por VPN (WireGuard), sectores, IPAM, OLT/ONU GPON, alertas de red y detección de cambios manuales.
- **Soporte y técnicos:** tickets, órdenes de trabajo y una vista "Mis órdenes" para cada técnico.
- **Avisos por SMS y WhatsApp:** recordatorios de pago y notificaciones automáticas.
- **Planilla e inventario:** empleados, adelantos, deducciones y bonos; almacén de equipos con kardex.
- Cambios de plan masivos por zona, demos temporales de velocidad y reporte de altas y bajas.
- Roles (administrador, cajero, técnico y soporte), bóveda de credenciales y bitácora de cambios.
- Marca propia del ISP: nombre, logo y color.

## Tecnología

| Capa | Stack |
|---|---|
| Backend | Django 5.2 · Django REST Framework · PostgreSQL · Django-Q2 (tareas programadas) |
| Frontend | Angular 21 · Angular Material |
| Red | MikroTik RouterOS API · WireGuard |
| Despliegue | Linux en AWS |
