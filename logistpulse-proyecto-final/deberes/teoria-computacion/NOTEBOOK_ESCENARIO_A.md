# 📓 Notebook Jupyter: Escenario A - Teoría de Computación

## 🎯 Contenido

El archivo **`notebooks/ESCENARIO_A.ipynb`** contiene el código ejecutable del Escenario A con:

1. **Importación de módulos** - Cargar algoritmos TSP
2. **Generación de datos** - Matriz de distancias aleatoria
3. **Comparación de algoritmos** (n=8):
   - Brute Force (exacto, O(n!·n))
   - Held-Karp (exacto, O(n²·2ⁿ))
   - Nearest Neighbor (heurística, O(n²))
   - 2-opt (mejora local)
4. **Benchmark** - Tamaños n=6 a 15
5. **Decisión para n=40** - Estrategia híbrida
6. **Simulación n=40** - NN+2-opt en producción
7. **Tabla comparativa** - 4 estrategias evaluadas
8. **Métricas de negocio** - SLA, ahorro, fallidos

---

## 🚀 Cómo ejecutar

### Opción 1: Desde Jupyter Web (recomendado)

```bash
# 1. Ir al directorio del proyecto
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final

# 2. Iniciar JupyterLab (si está parado)
make lab-teoria
# O si ya está en docker-compose:
# docker-compose -f docker-compose.jupyter-teoria.yml up

# 3. Abrir en navegador: http://localhost:8888

# 4. Navegar a: deberes/teoria-computacion/notebooks/ESCENARIO_A.ipynb

# 5. Ejecutar celdas con Shift+Enter
```

### Opción 2: Desde terminal (sin interfaz gráfica)

```bash
# Desde el directorio de proyecto
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final/deberes/teoria-computacion

# Instalar dependencias si es necesario
pip install -q pandas

# Ejecutar notebook como script Python
jupyter nbconvert --to notebook --execute ESCENARIO_A.ipynb

# O usar nbconvert para exportar a HTML:
jupyter nbconvert --to html ESCENARIO_A.ipynb
```

### Opción 3: En VS Code

```bash
# Abrir en VS Code
code notebooks/ESCENARIO_A.ipynb

# Instalar extensión Jupyter si no la tienes
# VS Code te pedirá Python kernel automáticamente
# Ejecutar celdas: Ctrl+Enter (o botón ▶)
```

---

## 📊 Qué esperar al ejecutar

Cada celda produce:

| Celda | Salida |
|-------|--------|
| **1** (Importar) | Matriz de distancias 9×9 (n=8 paradas) |
| **2** (Comparar n=8) | Tabla de 4 algoritmos con costo y tiempo |
| **3** (Benchmark n=6–15) | 10 filas: n, BF, HK, NN, 2-opt (ms y costo) |
| **4** (Decisión n=40) | Análisis: por qué NN+2-opt + Verificador V |
| **5** (Simulación n=40) | Tiempo real, costo, % mejora (NN vs 2-opt) |
| **6** (Tabla comparativa) | 4×7: Exacta HK, Heurística, OR-Tools, Nada |
| **7** (Métricas) | Fallidos, SLA, ahorro/mes, tiempo n=40 |

**Tiempo total**: ~5–10 segundos (depende del CPU)

---

## 🔧 Requisitos

- Python ≥ 3.8
- Pandas (para tablas)
- Módulos locales: `np_lab.tsp`, `np_lab.logistica`

```bash
# Instalar dependencias (si no las tienes)
pip install -q pandas

# Verificar módulos locales
python -c "from np_lab import tsp, logistica; print('✓ OK')"
```

---

## 📂 Estructura

```
deberes/teoria-computacion/
├── notebooks/
│   ├── ESCENARIO_A.ipynb              ← 👈 TÚ ESTÁS AQUÍ
│   └── 02_teoria_sobre_el_lakehouse.ipynb
├── np_lab/
│   ├── tsp.py                         (Held-Karp, NN, 2-opt, verify_tour)
│   ├── logistica.py                   (Knapsack, Bin Packing, Set Cover, etc.)
│   ├── bench.py                       (Benchmark CLI)
│   └── ...
├── tests/
│   ├── test_base.py
│   ├── test_logistica.py
│   └── ...
└── ESCENARIO_A_COMPLETADO.txt
```

---

## 🎓 Conexión con otros deberes

- **Deber 2 (Bases de Datos)**: Datos de entrada para simulación
- **Deber 3 (Desarrollo-Software)**: Autonomía básica (manual) → ELEVADA a nivel 2 (semi-automático)
- **Deber 4 (Diseño de Sistemas)**: Arquitectura: agente + gateway + lakehouse

---

## ✅ Validación

Para asegurar que todo funciona antes de ejecutar el notebook:

```bash
# 1. Tests unitarios
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final
make test-teoria
# Esperado: 185 passed, 1 skipped

# 2. Benchmark en línea de comandos
cd deberes/teoria-computacion
python -m np_lab.bench tsp 6 7 8 9 10 11 12
# Esperado: Tabla CSV con 21 filas

# 3. Simulación de negocio
make decision-lab
# Esperado: Tablas de KPIs por escenario

# 4. Agente local con solver
make agent-local LP_SOLVER_PLUGIN=np_lab.plugin:build
curl -s -X POST localhost:8090/plan | jq .
```

---

## 🐛 Troubleshooting

### Jupyter no inicia
```bash
# Revisar logs
docker-compose -f docker-compose.jupyter-teoria.yml logs jupyter

# O si usas make:
make lab-teoria  # Vuelve a intentar
```

### "ModuleNotFoundError: No module named 'np_lab'"
```bash
# Estás en el directorio equivocado
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final/deberes/teoria-computacion

# O añade a sys.path en la celda 1:
import sys
sys.path.insert(0, '.')
from np_lab import tsp
```

### "No module named 'pandas'"
```bash
pip install -q pandas
```

### Notebook no aparece en JupyterLab
```bash
# Refresca el navegador (Ctrl+Shift+R o Cmd+Shift+R)
# O abre directamente:
# http://localhost:8888/lab/tree/deberes/teoria-computacion/notebooks/ESCENARIO_A.ipynb
```

---

## 📌 Notas importantes

1. **Semilla aleatoria**: `random.seed(42)` → resultados reproducibles
2. **n=40 es heurística**: No es óptimo, pero es viable y rápido (<100ms)
3. **Verificador V**: O(n), certifica que la ruta es válida (TSP ∈ NP)
4. **2-opt**: max_passes=20 para limitar tiempo; más iteraciones = mejor calidad pero más lento
5. **Benchmark**: n≤12 es rápido; n=15+ depende del CPU (hasta 30s posible)

---

## 🔗 Referencias

- **Código**: `np_lab/tsp.py`, `np_lab/logistica.py`
- **Tests**: `tests/test_base.py`, `tests/test_logistica.py`
- **Documentación completa**: `informe/EVIDENCIA_TECNICA_ESCENARIO_A.md`
- **Presentación**: `informe/DIAPOSITIVAS_EXPOSICION_ESCENARIO_A.md`

---

**Estado**: ✅ Listo para ejecutar  
**Última actualización**: 30 de noviembre de 2026  
**Autor**: Copilot + randUSFQ
