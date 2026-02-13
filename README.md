# 📊 Sistema de Reportes Avanzados - Lab Next.js & PostgreSQL

Este proyecto es una aplicación web full-stack diseñada para la visualización de reportes analíticos de una base de datos de comercio electrónico. Utiliza una arquitectura moderna basada en contenedores, garantizando seguridad y escalabilidad.

## 🚀 Tecnologías Utilizadas

- **Frontend:** [Next.js 15](https://nextjs.org/) (App Router, Server Components).
- **Base de Datos:** [PostgreSQL 16](https://www.postgresql.org/).
- **Contenedores:** [Docker](https://www.docker.com/) & Docker Compose.

## 🛠️ Requisitos e Instalación

### Requisitos Previos

- Docker y Docker Compose instalados.
- Node.js 20+ (solo si se desea desarrollo local fuera de Docker).

### 🚀 Instrucciones de Inicio Rápido (One-Step Setup)

```bash
# 1. Crear el archivo .env
# Se agrega un .env de ejemplo, se debera adaptar al cada caso.
# 2. Levantar la infraestructura
docker compose up --build -d
```

Una vez finalizado, podrás acceder a:

🌐 Frontend: http://localhost:3000

## 📈 Reportes Implementados

El sistema cuenta con 5 reportes estratégicos consumidos exclusivamente a través de **Vistas (Views)**:

1.  **Gasto de Usuarios:** Clasificación dinámica entre usuarios _Premium_ y _Regular_ usando sentencias `CASE`.
2.  **Ventas por Categoría:** Resumen de ingresos y unidades vendidas por departamento.
3.  **Top Productos:** Productos con más de 5 ventas. Implementa **Paginación Server-side** y filtros validados con **Zod**.
4.  **Análisis Financiero (CTE):** Uso de _Common Table Expressions_ para calcular el gasto acumulado histórico por cliente. Incluye buscador por nombre parametrizado.
5.  **Ranking de Categorías:** Uso de **Window Functions** (`DENSE_RANK`) para clasificar productos por éxito de ventas dentro de su propia categoría.

---

## ⚖️ Trade-offs (Decisiones de Diseño)

- **Cálculos en SQL vs Next.js:** Se delegó el 100% de la lógica de agregación y clasificación a PostgreSQL. SQL está optimizado para procesar grandes volúmenes de datos; procesarlos en Node.js saturaría la memoria del servidor.

- **Validación en el Servidor:** Se utilizó Zod para los searchParams. Esto garantiza que el sistema no falle incluso si el usuario manipula manualmente la URL con tipos de datos incorrectos.

- **Paginación en BD vs Cliente:** Se implementó LIMIT y OFFSET en SQL para evitar el "Over-fetching", transfiriendo solo las filas necesarias por red.

## ⚡ Evidence of Performance (EXPLAIN ANALYZE)

**1. Reporte de Gasto Total (CTE)**

**Consulta:**

```
EXPLAIN ANALYZE SELECT \* FROM view_gasto_total_por_usuario_cte WHERE cliente ILIKE '%Ada%';
```

- **Resultado:**

```
Index Scan using idx_usuarios_nombre on usuarios... (cost=0.15..8.17 rows=1 width=40)
```

- **Explicación:** El motor utiliza el índice del nombre para filtrar rápidamente antes del JOIN, evitando un Sequential Scan.

**2. Ranking de Productos (Window Functions)**

**Consulta:**

```
EXPLAIN ANALYZE SELECT \* FROM view_ranking_productos_por_categoria;
```

- **Resultado:**

```
WindowAgg (cost=62.33..70.33 rows=400 width=52).
```

- **Explicación:** La DB realiza el ordenamiento por categoria_id en memoria para aplicar DENSE_RANK() eficientemente en una sola pasada.

## 🛡️ Threat Model (Modelo de Amenazas)

- **SQL Injection:** Prevenida mediante Tagged Templates en postgres.js. Las variables nunca se concatenan como strings, se pasan como parámetros tipados.

- **Exposición de Credenciales:** Las llaves residen exclusivamente en el entorno del servidor (.env). Nada se envía al Client Side.

- **Principio de Menor Privilegio (POLP):** Se creó un usuario app_user en SQL. Este usuario no tiene permisos para borrar (DELETE) o modificar (UPDATE) tablas; solo puede leer (SELECT) de las vistas autorizadas.

## 🤖 Bitácora de IA

- **Prompts clave:** 1. "Genera una vista en SQL que use Window Functions para rankear productos por categoría." 2. "Crea un Server Component en Next.js 15 que maneje paginación usando searchParams."

- **Validaciones realizadas:** Se verificó que la lógica de OFFSET fuera (page - 1) \* limit para evitar el salto incorrecto de registros.

- **Correcciones aplicadas:** Se ajustó el script de seed.sql tras detectar que la IA intentaba insertar valores en columnas generadas (subtotal), delegando el cálculo a la BD.

## 🛡️ Seguridad y Buenas Prácticas

- **Principio de Menor Privilegio:** La aplicación Next.js se conecta a la base de datos mediante un rol creado, el cual solo tiene permisos de `SELECT` sobre las vistas, protegiendo las tablas base.
- **Server Actions:** Toda la lógica de base de datos se ejecuta en el servidor. No se exponen credenciales ni cadenas de conexión al cliente.
- **Validación de Capas:** Se utiliza **Zod** para interceptar parámetros de URL malformados antes de que lleguen a la capa de persistencia.
- **Renderizado Dinámico:** Se forzó el uso de `force-dynamic` en rutas de reportes para garantizar datos frescos y evitar errores de conexión durante el build de Docker.

---

## 👨‍💻 Autor

- **Luis Antonio Selvas De Leon**
- Fecha: Enero 2026
