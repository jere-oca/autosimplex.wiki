Una vez instalada, se podrá acceder a la aplicación a través de http://localhost:3000/.

## Guía de Usuario

Aquí se presentan dos ejemplos estándar de Programación Lineal, uno de maximización y otro de minimización, con sus soluciones óptimas.


---

##  1. Ejemplo de Maximización (Problema de Producción)

Este es un escenario común donde una empresa quiere maximizar sus ganancias produciendo dos tipos de productos, cada uno con un beneficio diferente y consumiendo una cantidad diferente de recursos limitados.

### Planteamiento del Problema

Una fábrica produce dos productos, A y B.
* El producto A genera una ganancia de **$3** por unidad.
* El producto B genera una ganancia de **$2** por unidad.

Se tienen dos recursos limitados:
* **Recurso 1 (Máquina):** Se disponen de **100 horas**. El producto A requiere 2 horas y el producto B requiere 1 hora.
* **Recurso 2 (Mano de obra):** Se disponen de **80 horas**. El producto A requiere 1 hora y el producto B requiere 1 hora.

¿Cuántas unidades de A ($x_1$) y B ($x_2$) se deben producir para maximizar la ganancia?

---

###  Entrada para Autosimplex (Formato Matemático)

**Función Objetivo (Maximizar Z):**

$Z = 3x_1 + 2x_2$

**Sujeto a las siguientes restricciones:**
1.  $2x_1 + x_2 \le 100$ (Límite Recurso 1)
2.  $x_1 + x_2 \le 80$ (Límite Recurso 2)
3.  $x_1 \ge 0$
4.  $x_2 \ge 0$

---

### ✅ Solución Óptima (Resultado Esperado)

La aplicación debería mostrar el siguiente resultado:

* **Ganancia Máxima (Z):** $180$
* **Valor de $x_1$ (Producto A):** $20$ unidades
* **Valor de $x_2$ (Producto B):** $60$ unidades

> **Conclusión de la guía:** Para obtener la máxima ganancia de $180, la fábrica debe producir 20 unidades del Producto A y 60 unidades del Producto B.

---

### Paso 1: Configurar la cantidad de variables y restricciones
![Paso 1](https://github.com/user-attachments/assets/451753e0-7735-4344-b620-72aaf5329cb1)

### Paso 2: Seleccionar *Maximizar* e introducir el valor de las variables
![Paso 2](https://github.com/user-attachments/assets/c1e280a2-2b0c-4e56-b202-ac4a0c745b34)

### Paso 3: Introducir el valor de las restricciones
![Paso 3](https://github.com/user-attachments/assets/420db4a9-d633-403d-a28c-0947c9bfba14)

### Paso 4: Seleccionar *Resolver problema*
![Paso 4](https://github.com/user-attachments/assets/a206ab1f-68ce-4be4-97ec-f16791530c92)

### ✅ Solución Óptima y descarga en PDF
<img width="1044" height="512" alt="image" src="https://github.com/user-attachments/assets/05ed50ec-7f78-4cfc-8a58-31448b766441" />

---
---

##  2. Ejemplo de Minimización (Problema de Dieta)

Este es un escenario clásico donde se busca minimizar el costo de una dieta (o mezcla) cumpliendo con ciertos requisitos nutricionales mínimos.

### Planteamiento del Problema

Se deben mezclar dos tipos de alimentos, A y B, para cumplir con los requisitos mínimos de dos vitaminas.
* El alimento A cuesta **$5** por kg.
* El alimento B cuesta **$8** por kg.

Requisitos nutricionales mínimos:
* **Vitamina 1:** Se necesita un mínimo de **50 unidades**. El alimento A aporta 1 unidad y el alimento B aporta 1 unidad.
* **Vitamina 2:** Se necesita un mínimo de **80 unidades**. El alimento A aporta 1 unidad y el alimento B aporta 4 unidades.

¿Cuántos kg de A ($x_1$) y B ($x_2$) se deben comprar para minimizar el costo total?

---

###  Entrada para Autosimplex (Formato Matemático)

**Función Objetivo (Minimizar Z):**

$Z = 5x_1 + 8x_2$


**Sujeto a las siguientes restricciones:**
1.  $x_1 + x_2 \ge 50$ (Requisito Vitamina 1)
2.  $x_1 + 4x_2 \ge 80$ (Requisito Vitamina 2)
3.  $x_1 \ge 0$
4.  $x_2 \ge 0$

---

### ✅ Solución Óptima (Resultado Esperado)

La aplicación debería mostrar el siguiente resultado:

* **Costo Mínimo (Z):** $280$
* **Valor de $x_1$ (Alimento A):** $40$ kg
* **Valor de $x_2$ (Alimento B):** $10$ kg

> **Conclusión de la guía:** Para cumplir con los requisitos nutricionales al costo más bajo posible ($280), se deben comprar 40 kg del Alimento A y 10 kg del Alimento B.

---

### Paso 1: Configurar la cantidad de variables y restricciones
![Paso 1](https://github.com/user-attachments/assets/451753e0-7735-4344-b620-72aaf5329cb1)

### Paso 2: Seleccionar *Minimizar* e introducir el valor de las variables
![Paso 2](https://github.com/user-attachments/assets/46f8a077-4e55-4c03-86ea-3e3c3ac50165)

### Paso 3: Introducir el valor de las restricciones
![Paso 3](https://github.com/user-attachments/assets/8606d019-2c50-4bb1-8328-56592f840127)

### Paso 4: Seleccionar *Resolver problema*
![Paso 4](https://github.com/user-attachments/assets/a206ab1f-68ce-4be4-97ec-f16791530c92)

### ✅ Solución Óptima y descarga en PDF
<img width="1043" height="509" alt="image" src="https://github.com/user-attachments/assets/b24bae66-5e15-421f-ad22-e04aa9d21a05" />

