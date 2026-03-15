## Práctica de Python: conversor de JSON a CSV y de CSV a JSON usando POO

### Contexto

Una tienda de comercio electrónico ficticia llamada **NovaShop** necesita una herramienta interna para convertir datos de productos entre los formatos **JSON** y **CSV**.

El equipo de operaciones usa archivos **CSV** para revisar información rápidamente en Excel o Google Sheets, mientras que el equipo de desarrollo usa **JSON** para integraciones con APIs y sistemas internos.

Tu tarea será desarrollar un programa en **Python** aplicando **Programación Orientada a Objetos (POO)** para convertir archivos en ambos sentidos:

* de **JSON a CSV**
* de **CSV a JSON**

---

# Objetivo general

Construir una aplicación en Python que permita:

1. leer un archivo JSON con productos
2. convertirlo a CSV
3. leer un archivo CSV con productos
4. convertirlo a JSON

Todo el sistema debe estar diseñado usando **clases** y una estructura clara, reutilizable y mantenible.

---

# Requisitos funcionales

Tu programa debe cumplir con lo siguiente:

## 1. Conversión de JSON a CSV

El sistema debe:

* leer un archivo `.json`
* interpretar su contenido
* extraer los datos de los productos
* generar un archivo `.csv` equivalente

## 2. Conversión de CSV a JSON

El sistema debe:

* leer un archivo `.csv`
* interpretar sus filas y columnas
* convertir los datos a formato JSON
* generar un archivo `.json` equivalente

## 3. Manejo de archivos

El programa debe trabajar con archivos reales usando:

* `open()`
* `with`
* módulos estándar como `json` y `csv`

## 4. Uso de POO

Debes implementar la solución utilizando clases.

---

# Requisitos técnicos

Tu práctica debe incluir al menos los siguientes conceptos:

* clases y objetos
* atributos
* métodos
* encapsulación básica
* lectura y escritura de archivos
* uso de `json`
* uso de `csv`
* validaciones básicas
* manejo de errores con `try/except`

---

# Requisitos de diseño orientado a objetos

Debes crear una solución basada en clases. Puedes organizarla como quieras, pero como mínimo se espera una estructura similar a esta:

## Clase `Product`

Representa un producto del e-commerce.

### Atributos sugeridos

* `id`
* `nombre`
* `categoria`
* `precio`
* `stock`
* `marca`
* `sku`
* `activo`

### Responsabilidad

* representar un producto individual

---

## Clase `JsonManager`

Se encarga de:

* leer archivos JSON
* escribir archivos JSON

---

## Clase `CsvManager`

Se encarga de:

* leer archivos CSV
* escribir archivos CSV

---

## Clase `Converter`

Se encarga de:

* convertir de JSON a objetos `Product`
* convertir de objetos `Product` a CSV
* convertir de CSV a objetos `Product`
* convertir de objetos `Product` a JSON

---

# Reglas de la práctica

1. No debes resolver todo en un solo archivo con lógica suelta.
2. Debes separar responsabilidades usando clases.
3. Debes evitar repetir código.
4. Debes usar nombres claros para clases, métodos y variables.
5. Debes procurar que el programa pueda escalar si en el futuro se agregan más formatos.

---

# Estructura sugerida del proyecto

```text
conversor_ecommerce/
│
├── main.py
├── product.py
├── json_manager.py
├── csv_manager.py
├── converter.py
├── products.json
└── products.csv
```

---

# Comportamiento esperado

El programa debe permitir ejecutar al menos estos dos flujos:

## Flujo 1

* leer `products.json`
* convertir su contenido
* generar `products_from_json.csv`

## Flujo 2

* leer `products.csv`
* convertir su contenido
* generar `products_from_csv.json`

---

# Validaciones mínimas sugeridas

Tu programa debería validar, al menos:

* que el archivo exista
* que el archivo no esté vacío
* que el JSON tenga la estructura correcta
* que el CSV tenga las columnas esperadas
* que campos como `precio` y `stock` puedan convertirse a número
* que el campo `activo` pueda interpretarse como booleano

---

# Bonus opcional

Si quieres hacer la práctica más completa, puedes agregar:

* menú interactivo por consola
* conversión automática según la extensión del archivo
* una clase base para manejo genérico de archivos
* logs o mensajes informativos
* pruebas unitarias
* validación de tipos más estricta

---

# Resultado esperado

Al finalizar, deberías tener una aplicación capaz de:

* trabajar con datos de productos de un e-commerce ficticio
* convertir entre JSON y CSV
* aplicar POO de forma clara
* manipular archivos correctamente en Python

---

# Datos de prueba

A continuación tienes los archivos de prueba para usar en la práctica.

## Archivo `products.json`

```json
[
  {
    "id": 1,
    "name": "Laptop NovaBook 14",
    "category": "Technology",
    "price": 899.99,
    "stock": 15,
    "brand": "NovaTech",
    "sku": "NT-LAP-001",
    "active": true
  },
  {
    "id": 2,
    "name": "Mouse Inalámbrico AirClick",
    "category": "Accessories",
    "price": 24.5,
    "stock": 120,
    "brand": "ClickPro",
    "sku": "CP-MOU-014",
    "active": true
  },
  {
    "id": 3,
    "name": "Teclado Mecánico RGB",
    "category": "Accessories",
    "price": 79.99,
    "stock": 45,
    "brand": "KeyForce",
    "sku": "KF-KEY-210",
    "active": true
  },
  {
    "id": 4,
    "name": "Monitor UltraView 27",
    "category": "Monitors",
    "price": 249.99,
    "stock": 20,
    "brand": "VisionMax",
    "sku": "VM-MON-027",
    "active": false
  },
  {
    "id": 5,
    "name": "Base de Enfriamiento CoolPad X",
    "category": "Accessories",
    "price": 34.9,
    "stock": 60,
    "brand": "CoolGear",
    "sku": "CG-COO-009",
    "active": true
  }
]
```

---

## Archivo `products.csv`

```csv
id,name,category,price,stock,brand,sku,active
1,Laptop NovaBook 14,Technology,899.99,15,NovaTech,NT-LAP-001,True
2,Mouse Inalámbrico AirClick,Accessories,24.5,120,ClickPro,CP-MOU-014,True
3,Teclado Mecánico RGB,Accessories,79.99,45,KeyForce,KF-KEY-210,True
4,Monitor UltraView 27,Monitors,249.99,20,VisionMax,VM-MON-027,False
5,Base de Enfriamiento CoolPad X,Accessories,34.9,60,CoolGear,CG-COO-009,True
```

---

# Entregable esperado

Tu entrega debe incluir:

1. el código fuente en Python
2. las clases implementadas
3. los archivos de prueba
4. una breve explicación de cómo ejecutar el programa

---

# Instrucción final para el estudiante

Desarrolla una solución en Python orientada a objetos que permita convertir datos de productos de una tienda e-commerce ficticia entre archivos JSON y CSV, garantizando una estructura clara, reutilizable y fácil de mantener.