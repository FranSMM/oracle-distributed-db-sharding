# Distributed Wine Supply Chain System

![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![PL/SQL](https://img.shields.io/badge/PL%2FSQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Distributed Systems](https://img.shields.io/badge/Architecture-Distributed-blue?style=for-the-badge)

## TL;DR / Overview

This project implements a **High-Performance Distributed Database System** for managing a national wine supply chain across Spain. It solves the problem of data locality and availability by horizontally fragmenting data across 4 autonomous nodes while maintaining global data consistency and transparency through advanced PL/SQL triggers and consolidated views.

## Architecture & Tech Stack

The system is built on a **Shared-Nothing Architecture** using Oracle Database, designed to maximize local transaction performance and fault tolerance.

*   **Database Engine**: Oracle Database (PL/SQL)
*   **Architecture Pattern**: Distributed Database with Horizontal Fragmentation.
*   **Topology**: 4 Federated Nodes (`perro1`, `perro2`, `perro3`, `perro4`) corresponding to geographic regions.
*   **Transparency Layer**: `UNION ALL` Views for global data access.

### Network Topology & Fragmentation Strategy

The database is sharded geographically based on `Comunidad Autónoma` to ensure data resides closest to where it is most frequently accessed (Locality of Reference).

```mermaid
graph TD
    subgraph "Distributed Topology"
        N1[Node 1: CENTRO] -->|Castilla-León, Madrid...| DB1[(perro1)]
        N2[Node 2: LEVANTE] -->|Cataluña, Valencia...| DB2[(perro2)]
        N3[Node 3: NORTE] -->|Galicia, País Vasco...| DB3[(perro3)]
        N4[Node 4: SUR] -->|Andalucía, Canarias...| DB4[(perro4)]
    end

    App[Global Application Layer] -->|Reads| Views["Global Views (UNION ALL)"]
    App -->|Writes| Router["Location Router (PL/SQL)"]
    
    Views -.-> DB1
    Views -.-> DB2
    Views -.-> DB3
    Views -.-> DB4
    
    Router -.->|Direct Insert/Update| DB1
    Router -.->|Direct Insert/Update| DB2
    Router -.->|Direct Insert/Update| DB3
    Router -.->|Direct Insert/Update| DB4
```

## Key Technical Decisions

### 1. Transparent Horizontal Fragmentation
Data is not monolitic. We utilized **Horizontal Fragmentation** to partition the `CLIENTES`, `SUCURSALES`, `EMPLEADOS`, `VINOS`, and `PEDIDOS` tables.
*   **Constraint**: `get_nodo_destino` function dynamically routes write operations to the correct node based on the region.
*   **Benefit**: Optimizes query latency for local operations (O(1) access to local node) vs global O(N) queries.

### 2. Consistency via Complex Triggers
To maintain ACID properties in a distributed environment without a heavy 2PC (Two-Phase Commit) overhead for every transaction, we enforced strict business rules via triggers:
*   **Cross-Node Consistency**: `trg_pedido_delegacion` ensures that inter-branch stock requests (`PEDIDO`) are only generated when the wine cannot be supplied by the local delegation.
*   **Locality Enforcement**: `trg_check_delegacion_suministro` prevents clients from ordering from branches outside their geographic delegation, maintaining the business rule of regional operation.
*   **Inventory Integrity**: `trg_borrar_vino` and `trg_validarEliminacionProductor` prevent cascading deletions that would violate referential integrity across the supply chain.

### 3. Producers Replication
Unlike other entities, the `PRODUCTORES` table is **fully replicated** across all 4 nodes (`alta_productor` inserts into all nodes).
*   **Reasoning**: Producers are reference data with low write frequency but high read frequency (validation of wine origin). Replication eliminates the need for expensive network joins when validating new wines.

## Setup / Quickstart

To deploy this distributed system, executed the scripts in the following strict order to satisfy dependency injection:

```bash
# 1. Initialize Tables (Schema Definition)
sqlplus user/pass @tablas.sql

# 2. Create Global Views (Transparency Layer)
sqlplus user/pass @vistas.sql

# 3. Compile Stored Procedures (Routing Logic)
sqlplus user/pass @procedimientos.sql

# 4. Activate Triggers (Business Rules & Consistency)
sqlplus user/pass @disparadores.sql

# 5. Load Seed Data
sqlplus user/pass @datos.sql
```

## Contributors

*   **Francisco Sánchez-Montesinos Molinero**
*   **Inés Prados Garzón**
