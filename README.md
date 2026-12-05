# Simulador de Líneas de Espera en Supermercado

Proyecto final de la asignatura **Simulación de Sistemas** (Unidades 1, 3, 4, 5 y 7).  
Aplicación interactiva con interfaz en consola (TUI) desarrollada en Python para modelar el flujo de clientes en las cajas registradoras de un supermercado y determinar el número óptimo de cajeros.

## Módulos integrados
- **Unidad 3 — Generador Congruencial Mixto:** Genera secuencias pseudoaleatorias $r_i \in [0, 1)$.
- **Unidad 4 — Pruebas Estadísticas:** Valida uniformidad e independencia (Promedios $Z$, Kolmogorov-Smirnov, Poker de 3 dígitos y Corridas arriba/abajo).
- **Unidad 5 — Variables Aleatorias No-Uniformes:**
  - *Transformación Inversa (Exponencial):* Tiempos entre llegadas de clientes.
  - *Composición (Triangular):* Tiempos de atención y cobro en caja.
  - *Aceptación y Rechazo:* Estimación de volumen de artículos por carrito.
- **Unidad 1 & 7 — Teoría de Colas Multi-Servidor:** Simulación de eventos discretos para $1$ a $5$ cajas simultáneas con cálculo de KPIs y recomendación operativa.

## Instalación y ejecución
```bash
pip install -r requirements.txt
python main.py