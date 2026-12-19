# CalcuEmprende

> Proyecto de Datablitz. El código es privado; aquí se documenta el diseño, la infraestructura y los resultados.

**Calculadora financiera web para emprendedores.** Permite modelar un plan de negocio y evaluar su viabilidad financiera.

## Problema

Los emprendedores no cuentan con una herramienta sencilla pero potente para planificar y evaluar la viabilidad financiera de un nuevo emprendimiento. La idea nació de un economista y arquitecto de aplicaciones del equipo.

## Solución

El usuario se registra y puede:

1. **Modelar su plan de negocio**: inversión inicial, costos fijos y productos o servicios.
2. **Proyectar ventas**: precios, costos variables y proyecciones por producto.
3. **Evaluar la viabilidad**: la aplicación calcula flujo de caja, VAN y TIR, y entrega un reporte.

## Resultados

- Estuvo en **producción durante unos dos meses con cerca de 500 usuarios reales**.
- Actualmente está en pausa: se apagaron la base de datos y el servidor para evitar costos mientras se evalúa un nuevo módulo de evaluación de préstamos. La infraestructura sigue definida en AWS.

## Equipo y mi rol

Equipo de cuatro personas: infraestructura y DevOps, backend, frontend y ciencia de datos.

**Mi responsabilidad: infraestructura AWS y DevOps.**

- Diseño de la arquitectura en AWS: VPC, subredes públicas y privadas, Internet Gateway y Security Groups.
- Servidor EC2 con Docker, Docker Compose y Nginx (reverse proxy, servir React y SSL).
- Base de datos gestionada en RDS, en subredes privadas.
- IAM: usuarios, roles y políticas.
- CI/CD con GitHub Actions: construcción de imágenes Docker, publicación en ECR y despliegue.
- Administración de Linux y acceso seguro por SSH y Session Manager.

## Arquitectura

- **Región:** us-east-1.
- **Frontend:** SPA en React.
- **Backend:** Django para la lógica de negocio y los modelos; FastAPI como API gateway.
- **Base de datos:** MariaDB en RDS.
- **Contenedores:** servicios de frontend, backend, FastAPI y Nginx con Docker.
- **Despliegue:** imágenes en ECR, desplegadas en una EC2 mediante GitHub Actions.

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | React |
| Backend | Django, FastAPI |
| Base de datos | MariaDB (RDS) |
| Contenedores | Docker, Docker Compose |
| Servidor web | Nginx |
| Nube | AWS (VPC, EC2, RDS, IAM, ECR) |
| CI/CD | GitHub Actions |

## Decisiones de arquitectura

| Decisión | Motivo |
|---|---|
| Una sola EC2 | Simplicidad para un volumen bajo de usuarios |
| Docker | Portabilidad, uso eficiente de recursos y arquitectura de microservicios |
| RDS separado de la EC2 | Cada componente especializado: la EC2 despliega la aplicación y la base de datos vive en un servicio gestionado |
| Nginx | Reverse proxy, servir React y terminar SSL |
| GitHub Actions y ECR | Buena integración con AWS y flujo sencillo |
| MariaDB | Decisión del equipo de backend |

## Lo que aprendí

- Lo más difícil fue implementar el CI/CD. Los primeros despliegues fueron manuales, y automatizarlos fue lo que más valor aportó.
- Con una sola EC2 no hay redundancia, y estar solo en us-east-1a añade latencia.

## Qué haría hoy

- Añadir redundancia al servidor de aplicación.
- Buscar una alternativa para reducir la latencia de los usuarios.
- Considerar Kubernetes si se agregan nuevos módulos.
