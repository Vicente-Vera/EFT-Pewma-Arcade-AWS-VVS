# EFT-Pewma-Arcade-AWS-VVS - Plataforma Pewma Games 1.0

**Estudiante:** Vicente Vera Soto

**Prefijo de Recursos:** `vvs`

**Asignatura:** CCY0010 Soluciones Cloud

## Descripción de la Plataforma
Arquitectura de tres capas desplegada en AWS (us-east-1) para el lanzamiento de Pewma Arcade. Utiliza un Application Load Balancer y un Auto Scaling Group para soportar el peak de jugadores, una base de datos RDS PostgreSQL Multi-AZ para alta disponibilidad, y un bucket S3 privado para los archivos estáticos. Las credenciales están protegidas mediante AWS Secrets Manager.

## Lista de Recursos Creados
*   **Red:** VPC (`pewma-vvs-vpc`), Subredes públicas y privadas (`pewma-vvs-subnet-...`), Internet Gateway, Tablas de rutas.
*   **Seguridad:** Security Groups encadenados (`pewma-vvs-sg-alb`, `pewma-vvs-sg-app`, `pewma-vvs-sg-db`).
*   **Cómputo:** Launch Template (`pewma-vvs-lt`), Application Load Balancer (`pewma-vvs-alb`), Target Group (`pewma-vvs-tg`), Auto Scaling Group (`pewma-vvs-asg`).
*   **Base de Datos:** RDS PostgreSQL (`pewma-vvs-db`), DB Subnet Group (`pewma-vvs-db-subnets`).
*   **Almacenamiento:** Bucket S3 (`pewma-vvs-arcade`).

## Archivos del Repositorio
*   `README.md`: Este archivo.
*   `user-data.sh`: Script de arranque de las instancias EC2.
*   `diagrama.png`: Diagrama de arquitectura de la plataforma.
*   `Informe Pewma Games VVS.docx`: Informe completo.

