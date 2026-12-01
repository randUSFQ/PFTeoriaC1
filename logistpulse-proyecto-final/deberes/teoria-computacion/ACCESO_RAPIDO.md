# 🚀 ACCESO RÁPIDO AL NOTEBOOK

## 📍 El archivo ya está creado y listo

```
✅ Archivo: notebooks/ESCENARIO_A.ipynb
✅ Validación: Todos los tests pasaron
✅ Tamaño: 16 KB
```

---

## 🎯 Tres formas de acceder

### 1️⃣ **Jupyter Web (Recomendado)**

```bash
# 1. Ir al proyecto
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final

# 2. Iniciar Jupyter (si está parado)
make lab-teoria

# 3. Abrir en navegador
http://localhost:8888

# 4. Navegar a:
# deberes/teoria-computacion/notebooks/ESCENARIO_A.ipynb

# 5. Ejecutar celdas con Shift+Enter
```

---

### 2️⃣ **VS Code (Local)**

```bash
# Abrir archivo directamente
code /workspaces/PFTeoriaC1/logistpulse-proyecto-final/deberes/teoria-computacion/notebooks/ESCENARIO_A.ipynb

# VS Code abrirá el notebook con kernel Python
# Ejecutar celdas: Ctrl+Enter
```

---

### 3️⃣ **Script Python (Sin Jupyter)**

```bash
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final/deberes/teoria-computacion
python3 demo_escenario_a.py
```

---

## 📊 Qué contiene el notebook

| Celda | Contenido | Tiempo |
|-------|-----------|--------|
| 1 | Introducción + Importación | <1s |
| 2 | Generación de datos | <1s |
| 3 | Comparación n=8 (4 algoritmos) | <5s |
| 4 | Benchmark n=6–15 | ~2–5min |
| 5 | Decisión para n=40 | <1s |
| 6 | Simulación n=40 | <1s |
| 7 | Tabla comparativa | <1s |
| 8 | Métricas de éxito | <1s |
| 9 | Resumen ejecutivo | <1s |

**Total**: ~5–10 minutos (dependiendo de CPU)

---

## ⚡ Fast path (si necesitas rapidez)

Ejecuta solo estas celdas:
1. Celdas 1–3: Importar + Comparación n=8 (~10s)
2. Celda 4: Benchmark hasta n=12 (reduce el loop) (~30s)
3. Celdas 5–9: Decisión y métricas (~5s)

**Total**: ~45 segundos

---

## 🔗 Otros recursos

```
Teoría de Computación (esta carpeta):
├── ESCENARIO_A.ipynb              ← NOTEBOOK
├── NOTEBOOK_ESCENARIO_A.md        ← Guía completa
├── RESUMEN_NOTEBOOK.txt           ← Este archivo
├── demo_escenario_a.py            ← Script ejecutable
└── informe/
    ├── README_ESCENARIO_A.md              (1 página)
    ├── ANALISIS_ESCENARIO_A.md           (4 páginas)
    ├── DIAPOSITIVAS_EXPOSICION_ESCENARIO_A.md  (11 slides)
    └── EVIDENCIA_TECNICA_ESCENARIO_A.md (13 páginas)
```

---

## ✅ Validación completada

```
✓ Test 1: Held-Karp en n=8        → 1.17ms
✓ Test 2: Held-Karp en n=12       → 40.91ms  
✓ Test 3: Held-Karp en n=15       → 552.15ms
✓ Test 4: NN+2-opt en n=40        → 19.29ms (viable)
✓ Verificador V: PASS

Resultado: ✅ TODOS LOS TESTS PASARON
```

---

## 🎓 Contenido de aprendizaje

El notebook enseña:

1. **TSP exacto**: Held-Karp (DP sobre subconjuntos)
2. **TSP heurístico**: Nearest Neighbor + 2-opt
3. **Teoría de complejidad**: O(n!), O(n²·2ⁿ), O(n²), O(n)
4. **NP y verificadores**: Certificadores polinomiales
5. **Decisiones en ingeniería**: Trade-offs exacto vs heurístico
6. **Benchmarking**: Medición de tiempo y escalabilidad

---

## 📞 Si algo no funciona

**Jupyter no inicia:**
```bash
docker-compose logs jupyter
# O simplemente:
make lab-teoria
```

**"ModuleNotFoundError: No module named 'np_lab'":**
```bash
cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final/deberes/teoria-computacion
python -c "from np_lab import tsp; print('✓ OK')"
```

**Pandas no está instalado:**
```bash
pip install -q pandas
```

---

## 🎯 Próximos pasos después del notebook

1. **Leer** documentación técnica completa: `EVIDENCIA_TECNICA_ESCENARIO_A.md`
2. **Ver** presentación: `DIAPOSITIVAS_EXPOSICION_ESCENARIO_A.md`
3. **Ejecutar** validación completa:
   ```bash
   cd /workspaces/PFTeoriaC1/logistpulse-proyecto-final
   make test-teoria
   ```
4. **Desplegar** simulación de negocio:
   ```bash
   make decision-lab
   make autonomia
   ```

---

**Estado**: ✅ Listo para usar

**Última actualización**: 30 de noviembre de 2026

**Autor**: Copilot + randUSFQ
