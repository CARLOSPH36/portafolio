# Alerta Agro

> Proyecto del Diplomado en Innovación e Integración Tecnológica (IEST Cibertec, 2026). **En producción.**

**Plataforma web progresiva de alerta temprana de precios y comercialización agrícola para agricultores de Ica.**

- Demo en vivo: https://agro-alerta-app.vercel.app/
- Código: https://github.com/CARLOSPH36/agro-alerta-app

## Problema

Ica es clave para el agro: concentra cerca del 15% de la producción nacional de maíz amarillo duro y es el tercer productor nacional de espárrago. Aun así, el agricultor decide a ciegas:

- No conoce el precio actual del día ni puede compararlo con años anteriores.
- Ignora las cotizaciones internacionales.
- Eso provoca siembras concentradas en los mismos cultivos, sobreoferta, precios a la baja y ventas a intermediarios a bajo precio.

La información existe (el mercado mayorista publica más de 30 productos al día), pero está dispersa en PDF y portales técnicos. **La brecha es de diseño y de canales, no de datos.**

## Solución

- **Precios al instante:** precio actual del día, comparación histórica y referencia internacional.
- **Alertas automáticas:** semáforo verde, amarillo y rojo, y notificaciones push cuando el precio cae bruscamente.
- **Marketplace:** el agricultor publica su cosecha y el comprador lo contacta directo por WhatsApp.
- **Calculadora de ingresos** y gestión de catálogo.
- **Web progresiva (PWA):** responsive, con modo offline y acceso por roles.

## Arquitectura (serverless en AWS)

Flujo principal: **Frontend PWA → API Gateway → AWS Lambda → DynamoDB**

| Componente | Función |
|---|---|
| React + TypeScript (PWA) | Interfaz para celular y computadora |
| Amazon API Gateway | Endpoints REST |
| AWS Lambda | Lógica de negocio |
| DynamoDB | Usuarios, precios y ofertas |
| Amazon Cognito | Registro, autenticación y roles |
| EventBridge + ETL | Descarga diaria de precios del mercado mayorista y de la FAO |
| SNS + Firebase Cloud Messaging | Alertas push al celular |
| Vercel | Hosting del frontend |

Sin servidores que administrar y con costos mínimos gracias a la capa gratuita de AWS.

## Decisiones de arquitectura

| Decisión | Motivo |
|---|---|
| Arquitectura serverless | Sin servidores que administrar y costos mínimos con la capa gratuita de AWS |
| Frontend en Vercel | Ofrece HTTPS sin comprar un dominio; permite validar la primera fase antes de invertir en un dominio propio |

## Objetivos medibles

| Objetivo | Indicador |
|---|---|
| Reducir 80% el tiempo de búsqueda del precio actual y su comparación histórica (primer mes) | Segundos en la app frente a minutos buscando en PDF o con intermediarios |
| Monitorear 10 productos del mercado mayorista (primer trimestre) | Productos integrados y actualizados automáticamente |
| Que el 90% de las alertas sean útiles para el grupo piloto (segundo mes) | Alertas calificadas como útiles sobre el total enviadas |
| Implementar el marketplace de ofertas de cosecha (primer trimestre) | Ofertas contactadas sobre ofertas publicadas |

## Viabilidad financiera (proyección)

| Indicador | Valor |
|---|---|
| Inversión inicial | S/ 3,000 (100% recursos propios, sin deuda) |
| Tasa de descuento (CMCP = COK) | 20% |
| VAN | S/ 9,175.93 |
| TIR | 113.84% |
| Recuperación de la inversión | Período 2 |

Con ingresos 30% menores, el VAN sigue siendo positivo (S/ 3,981.48).

## Beneficiarios

- **Directos:** pequeños y medianos agricultores de Ica, asociaciones y cooperativas, extensionistas y técnicos de campo.
- **Indirectos:** compradores y empresas mayoristas, MIDAGRI y gobiernos regionales, acopiadores y proveedores de internet y de nube.

## Mi rol

Diseño y desarrollo completo del proyecto: arquitectura serverless en AWS, backend, ingesta de precios, sistema de alertas, frontend y despliegue.

## Próximos pasos

- Adquirir un dominio propio con HTTPS una vez validada la primera fase.
