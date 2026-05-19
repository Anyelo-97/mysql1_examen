# Base de Datos - Pizzería

## Creación de la Base de Datos

```sql
CREATE DATABASE pizzeria;
USE pizzeria;
```

---

# Creación de Tablas

## Tabla: pizzas

```sql
CREATE TABLE pizzas(
    id_pz INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    ingredientes VARCHAR(255) NOT NULL,
    precio DOUBLE(10,2) NOT NULL
);
```

## Tabla: panzarottis

```sql
CREATE TABLE panzarottis(
    id_ps INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    ingredientes VARCHAR(255) NOT NULL,
    precio DOUBLE(10,2) NOT NULL
);
```

## Tabla: bebidas

```sql
CREATE TABLE bebidas(
    id_bb INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    ingredientes VARCHAR(255) NOT NULL,
    precio DOUBLE(10,2) NOT NULL
);
```

## Tabla: postres

```sql
CREATE TABLE postres(
    id_pt INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    ingredientes VARCHAR(255) NOT NULL,
    precio DOUBLE(10,2) NOT NULL
);
```

## Tabla: otros

```sql
CREATE TABLE otros(
    id_ot INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    ingredientes VARCHAR(255) NOT NULL,
    precio DOUBLE(10,2) NOT NULL
);
```

## Tabla: adiciones

```sql
CREATE TABLE adiciones(
    id_ad INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    precio DOUBLE(10,2) NOT NULL
);
```

## Tabla: combos

```sql
CREATE TABLE combos(
    id_cb INT PRIMARY KEY AUTO_INCREMENT,
    nombre_pz VARCHAR(255) NOT NULL,
    nombre_ps VARCHAR(255) NOT NULL,
    nombre_bb VARCHAR(255) NOT NULL,
    nombre_pt VARCHAR(255) NOT NULL,

    id_pz INT,
    id_ps INT,
    id_bb INT,
    id_pt INT,

    total DOUBLE(10,2) NOT NULL,

    FOREIGN KEY (id_pz) REFERENCES pizzas(id_pz),
    FOREIGN KEY (id_ps) REFERENCES panzarottis(id_ps),
    FOREIGN KEY (id_bb) REFERENCES bebidas(id_bb),
    FOREIGN KEY (id_pt) REFERENCES postres(id_pt)
);
```

## Tabla: clientes

```sql
CREATE TABLE clientes(
    id_cl INT PRIMARY KEY AUTO_INCREMENT UNIQUE,
    nombre VARCHAR(255) NOT NULL,
    celular VARCHAR(20) NOT NULL
);
```

## Tabla: pedidos

```sql
CREATE TABLE pedidos(
    id_pd INT PRIMARY KEY AUTO_INCREMENT UNIQUE,

    id_pz INT,
    id_ps INT,
    id_bb INT,
    id_pt INT,
    id_cb INT,
    id_ot INT,
    id_ad INT,
    id_cl INT,

    tipo_pedido VARCHAR(255) DEFAULT("Consumir_pizzeria") NOT NULL,
    total DOUBLE NOT NULL,
    fecha DATETIME DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (id_pz) REFERENCES pizzas(id_pz),
    FOREIGN KEY (id_ps) REFERENCES panzarottis(id_ps),
    FOREIGN KEY (id_bb) REFERENCES bebidas(id_bb),
    FOREIGN KEY (id_pt) REFERENCES postres(id_pt),
    FOREIGN KEY (id_cb) REFERENCES combos(id_cb),
    FOREIGN KEY (id_ot) REFERENCES otros(id_ot),
    FOREIGN KEY (id_ad) REFERENCES adiciones(id_ad),
    FOREIGN KEY (id_cl) REFERENCES clientes(id_cl)
);
```

---

# Inserción de Datos

## Datos de la Tabla: pizzas

```sql
INSERT INTO pizzas(nombre, ingredientes, precio)
VALUES
("Pepperoni", "pepperoni", 8000.00),
("Hawaiana", "Piña", 8000.00),
("Pollo_champiñon", "Pollo_champiñon", 7000.00);
```

## Datos de la Tabla: panzarottis

```sql
INSERT INTO panzarottis(nombre, ingredientes, precio)
VALUES
("Pepperoni", "pepperoni", 9000.00),
("Hawaiana", "Piña", 9000.00),
("Pollo_champiñon", "Pollo_champiñon", 8000.00);
```

## Datos de la Tabla: bebidas

```sql
INSERT INTO bebidas(nombre, ingredientes, precio)
VALUES
("Frappe", "oreo_leche_cremabatida", 11000.00),
("Batido", "Fresas_leche_cremabatida", 11000.00),
("Limonada", "Limon_azucar_agua", 5000.00);
```

## Datos de la Tabla: postres

```sql
INSERT INTO postres(nombre, ingredientes, precio)
VALUES
("Brownie", "Chocolate_leche_azucar", 6000.00),
("Fresas_con_crema", "Fresas_cremabatida", 7000.00),
("Helado", "Vainilla", 4000.00);
```

## Datos de la Tabla: otros

```sql
INSERT INTO otros(nombre, ingredientes, precio)
VALUES
("Extra_queso", "Quesochedar", 2000.00),
("Salsas", "Tartara", 1000.00),
("Tocineta", "Tocineta", 2000.00);
```

## Datos de la Tabla: adiciones

```sql
INSERT INTO adiciones(nombre, precio)
VALUES
("Extra_queso", 2000.00),
("Salsas", 1000.00),
("Tocineta", 2000.00);
```

## Datos de la Tabla: combos

```sql
INSERT INTO combos(
    nombre_pz,
    nombre_ps,
    nombre_bb,
    nombre_pt,
    total
)
VALUES
("Hawaiana", "Pepperoni", "Frappe", "Helado", 30000.00),
("Pollo_champiñon", "Hawaiana", "Batido", "Brownie", 34000.00),
("Pepperoni", "Pollo_champiñon", "Limonada", "Fresas_con_crema", 38000.00);
```

## Datos de la Tabla: clientes

```sql
INSERT INTO clientes(nombre, celular)
VALUES
("Raul", "3145780857"),
("Maria", "3188708944"),
("Jose", "3162580868");
```

## Datos de la Tabla: pedidos

```sql
INSERT INTO pedidos(
    id_pz,
    id_ps,
    id_bb,
    id_cl,
    total
)
VALUES
(1, 1, 1, 1, 30000.00);
```
