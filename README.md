# 📊 Dashboard de Desempeño Comercial 2024–2025 | Andes Retail Group

Dashboard ejecutivo en **Power BI** que analiza la caída de ingresos de una empresa de retail con operaciones en **Perú, Chile y Colombia**, identifica su causa principal y propone acciones de negocio.

> Proyecto desarrollado en el bootcamp de **Data Analytics de TripleTen** (Sprint 10: Construye historias visuales claras). Los datos son ficticios y se usan con fines educativos.

---

## 🎯 Pregunta de negocio

En 2025 los ingresos de Andes Retail Group cayeron frente a 2024. La dirección necesita saber:

1. **¿Cómo ha evolucionado el ingreso total entre 2024 y 2025?** (Vista Overview)
2. **¿Por qué cayeron los ingresos y qué acciones priorizar?** (Vista Detalle)

---

## 💡 Hallazgos principales

| Indicador | 2024 | 2025 | Variación |
|---|---|---|---|
| Ingresos | 2,86 M | 2,67 M | **−6,8 %** |
| Ganancia | 1,01 M | 0,94 M | −6,9 % |
| Pedidos | 2.550 | 2.450 | −3,9 % |
| Ticket promedio | 1.123 | 1.089 | −3,0 % |
| Margen | 35 % | 35 % | estable |

- **El problema es de volumen, no de rentabilidad:** el margen se mantiene en 35 % en todos los segmentos, regiones y categorías.
- **La causa principal:** las ventas a **clientes Premium en verano (dic–feb)** cayeron **−27,7 %** y explican cerca del **86 %** de la caída total del año.
- El **verano** es la temporada más fuerte (≈40 % de los ingresos) y la que más cae (−16,6 %).
- **Perú (−10,4 %)**, la **región Sur (−12,1 %)** y **Electrónica (−11,3 %)** son las caídas más fuertes por país, región y categoría.
- **Hogar (+3,3 %)**, la **región Norte (+0,6 %)** y el segmento **Económico (+5,9 %)** se mantienen o crecen.
- Un pedido de "Venta Alta" (≥ 1.000) representa el 44 % de los pedidos, pero genera el **72 % de los ingresos**.

### ✅ Acciones recomendadas
1. **Retener a los clientes Premium antes del verano**, con campañas de fidelización en octubre–noviembre.
2. **Plan comercial para Perú y la región Sur**, donde la caída es mayor.
3. **Revisar el surtido de Electrónica** y replicar lo que funciona en Hogar.

---

## 🖥️ El dashboard

### Vista 1: Overview ejecutivo
Lectura rápida del negocio: 4 KPIs (ingresos, ganancia, pedidos y ticket promedio), tendencia mensual 2024 vs. 2025 con líneas de máximo y mínimo, y comparaciones por país y por segmento de cliente.

![Vista Overview](overview.jpeg)

### Vista 2: Análisis detallado
Diagnóstico de la caída: ingresos por estación, matriz de variación % por segmento × estación con formato condicional, tablas de desempeño por región y por categoría, y acciones recomendadas.

![Vista Detalle](detalle.jpeg)

### Decisiones de diseño
- **Narrativa SCQA** (Situación, Complicación, Pregunta, Respuesta): cada visual tiene un subtítulo con su mensaje, y el orden de lectura va de lo general a la causa concreta.
- **Código de color consistente:** gris para 2024 y azul para 2025 en todo el dashboard; rojo y azul reservados solo para la variación % (caída / aumento).
- **Menos gráficos, más claridad:** en la vista Detalle se usaron tablas en lugar de más barras, para leer en un solo lugar ingresos, variación, pedidos, clientes y margen.
- **Filtros:** Año (sincronizado entre las dos vistas), Segmento y País, además de las interacciones entre visuales.

---

## 🛠️ Proceso

### 1. Preparación de datos (Power Query)
- Fecha del pedido con configuración regional **Español (Colombia)**.
- Corrección de tipos de datos (enteros, decimales y texto).
- Columna condicional **`Nivel_Venta`**: "Venta Alta" si `Ingresos` ≥ 1.000; si no, "Venta Baja".
- Validación con **Perfil de columna** sobre todo el conjunto de datos: 100 % de valores válidos, sin errores ni vacíos.

### 2. Medidas DAX

```DAX
Ingresos totales = SUM(Ventas[Ingresos])
Ganancia         = SUM(Ventas[Ingresos]) - SUM(Ventas[Costo])
Margen %         = DIVIDE([Ganancia], SUM(Ventas[Ingresos]))
Pedidos          = COUNT(Ventas[ID_Pedido])
Clientes únicos  = DISTINCTCOUNT(Ventas[ID_Cliente])
Ticket promedio  = DIVIDE(SUM(Ventas[Ingresos]), COUNT(Ventas[ID_Pedido]))
Ingresos 2024    = CALCULATE(SUM(Ventas[Ingresos]), YEAR(Ventas[Fecha_Pedido]) = 2024)
Ingresos 2025    = CALCULATE(SUM(Ventas[Ingresos]), YEAR(Ventas[Fecha_Pedido]) = 2025)
Variación %      = DIVIDE([Ingresos 2025] - [Ingresos 2024], [Ingresos 2024])
```

> En el archivo, la tabla se llama `Andes_Retail_Group_2024_2025`; aquí se abrevia como `Ventas` para facilitar la lectura.

### 3. Visualización y narrativa
Dos vistas construidas a partir de una planificación previa (pregunta, KPIs, gráfico por pregunta, jerarquía visual y filtros), con la historia contada en modelo **SCQA** y un mensaje ejecutivo de cierre para el equipo.

---

## 📁 Estructura del repositorio

```
├── README.md
├── proyecto9_adriana_cruz.pbix                                # Dashboard de Power BI
├── S10 Proyecto_VersionEstudiante_Desempeno_Comercial.ipynb   # Planificación, narrativa SCQA y mensaje ejecutivo
├── overview.jpeg                                              # Captura de la vista Overview
└── detalle.jpeg                                               # Captura de la vista Detalle
```

---

## 📋 Dataset

5.000 pedidos entre el 01/01/2024 y el 31/12/2025, con 12 columnas:

| Columna | Descripción |
|---|---|
| `ID_Pedido` | Identificador del pedido |
| `Fecha_Pedido` | Fecha del pedido |
| `Estación` | Estación del año (Verano, Otoño, Invierno, Primavera) |
| `ID_Cliente` | Identificador del cliente (3.821 clientes únicos) |
| `Segmento_Cliente` | Económico, Estándar o Premium |
| `Región` | Norte, Centro o Sur |
| `País` | Chile, Colombia o Perú |
| `Categoría_Producto` | Deportes, Electrónica, Hogar o Ropa |
| `Unidades_Vendidas` | Unidades del pedido |
| `Precio_Unitario` | Precio por unidad |
| `Ingresos` | Ingresos del pedido |
| `Costo` | Costo del pedido |

---

## ▶️ Cómo abrir el proyecto

1. Descarga o clona este repositorio.
2. Abre `proyecto9_adriana_cruz.pbix` con **Power BI Desktop** (gratuito, para Windows).
3. Si Power BI pide actualizar la ruta del Excel, ve a **Transformar datos → Configuración de origen de datos** y apunta a tu copia de `Andes_Retail_Group_2024_2025.xlsx`.

---

## 🧰 Herramientas

- **Power BI Desktop**: Power Query, modelado, DAX y visualización
- **Jupyter Notebook**: documentación del proceso y la narrativa
- **Excel**: fuente de datos

---

## 👩‍💻 Autora

**Adriana Cruz**
Data Analyst en formación | TripleTen

<!-- Agrega aquí tu LinkedIn o correo, por ejemplo:
[LinkedIn](https://www.linkedin.com/in/tu-usuario) -->
