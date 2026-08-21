# Reporte interactivo de aging de proveedores

Dashboard web desarrollado para analizar la antigüedad de saldos pendientes de proveedores.

## Objetivo

El reporte permite visualizar la deuda total, identificar saldos vencidos y analizar la exposición por proveedor y rango de vencimiento.

Los datos publicados fueron anonimizados para proteger la identidad de los proveedores y de la empresa.

## Funcionalidades

- Resumen ejecutivo consolidado.
- Separación entre proveedores locales y del exterior.
- Filtros por proveedor, estado y rango de vencimiento.
- Indicadores de deuda vencida y deuda próxima a vencer.
- Ranking de principales exposiciones.
- Tabla detallada de comprobantes.
- Campo de seguimiento almacenado localmente en el navegador.
- Diseño adaptable a computadoras y dispositivos móviles.

## Tecnologías utilizadas

- HTML5 para la estructura.
- CSS3 para el diseño y la adaptación a diferentes pantallas.
- JavaScript para filtros, cálculos e interactividad.
- GitHub Pages para la publicación.

## Implementación

El proyecto está contenido en un único archivo `index.html`.

Dentro del archivo se encuentran:

1. La estructura principal del reporte.
2. Los estilos visuales.
3. Los datos anonimizados.
4. La lógica para calcular vencimientos y saldos.
5. Las funciones de filtrado y actualización de indicadores.
6. Tres vistas integradas mediante `iframe` y contenido `srcdoc`.

No requiere librerías externas, instalación ni servidor.

## Privacidad

Los nombres originales de los proveedores y la identidad visual de la empresa fueron eliminados. Los proveedores se identifican mediante nombres genéricos como:

- `Proveedor Local 001`
- `Proveedor Exterior 001`

## Demo

[Ver reporte funcionando](https://milagroslorenzatti-cmyk.github.io/reporte-aging/)