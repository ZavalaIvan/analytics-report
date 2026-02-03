# Propuesta ajustada: Sistema de reportes web

## Enfoque general
Sistema de reportes mensuales para clientes, operado por un administrador que carga datos manualmente y genera reportes basados en plantillas reutilizables. Cada cliente accede únicamente a sus reportes para visualizar resultados históricos.

## Arquitectura mínima
- **Frontend web**: interfaz responsiva para clientes y panel de administración básico.
- **Backend**: API simple para autenticación, carga de datos y consulta de reportes.
- **Base de datos**: almacenamiento relacional para clientes, reportes, plantillas y métricas.

## Flujo mensual de trabajo
1. **Crear reporte mensual**: el administrador crea el reporte para un cliente y selecciona una plantilla.
2. **Cargar datos**: el administrador ingresa métricas (manual o importación simple).
3. **Publicar**: el reporte queda disponible para el cliente.
4. **Visualización**: el cliente inicia sesión y revisa su historial mensual.

## Modelo de datos (simple y orientado a reportes)
- **clientes**: datos básicos del cliente.
- **usuarios**: credenciales y rol (admin/cliente).
- **plantillas**: definición de widgets y métricas esperadas.
- **reportes**: reporte mensual por cliente (periodo, estado).
- **metricas**: catálogo de métricas base y personalizadas.
- **valores_metricas**: valores capturados por reporte.

## Pantallas mínimas
- **Login** (admin/cliente)
- **Panel admin**
  - clientes
  - plantillas
  - crear reporte
  - carga de métricas
- **Panel cliente**
  - dashboard del mes
  - historial mensual
