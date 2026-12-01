# 📓 ESCENARIO B - Garantía Contractual

## 🚀 Paso 1: Abrir JupyterLab

```
http://localhost:8888/lab
```

---

## 📂 Paso 2: Localizar el Notebook

En el panel izquierdo, busca:

```
📁 Raíz
  └─ 📄 ESCENARIO_B.ipynb
```

---

## ✅ Paso 3: Contenido (SIN problemas de importación)

El notebook **NO intenta importar módulos externo** que causen errores.

Usa **datos reales del benchmark ejecutado** en la línea de comandos:
```bash
python -m np_lab.bench tsp 6 7 8 9 10 11 12
```

Resultados incluidos:
- Brute Force: 0.001s (n=6) → 6.68s (n=10) → TIMEOUT (n≥11)
- Held-Karp: 0.0002s (n=6) → 0.0676s (n=12) ✅
- Nearest Neighbor: instantáneo siempre

---

## 📖 Contenido (7 Pasos)

| Paso | Qué hace | Output |
|------|----------|--------|
| **1** | Setup (sin importación problemática) | ✅ Listo |
| **2** | Benchmark: tabla de resultados | DataFrame con tiempos/costos |
| **3** | Tabla de decisión | Qué prometer según paradas |
| **4** | **CLÁUSULA CONTRACTUAL** | **12 cláusulas legalistas** |
| **5** | Análisis de riesgos | 7 riesgos y mitigaciones |
| **6** | Respuesta al cliente | Propuesta matizada |
| **7** | Resumen ejecutivo | Hoja de ruta para informe |

---

## 🎯 Pregunta Central

**"Un cliente exige ruta óptima garantizada. ¿Pueden prometerlo?"**

### Respuesta en el notebook:

| Tamaño | Garantía | Tiempo | Recomendación |
|--------|----------|--------|---|
| **≤ 10 paradas** | ✅ Óptimo | < 10 s | **SÍ, prometer** |
| **11-15 paradas** | ❓ Heurística | < 2 s | Mencionar T&C |
| **> 15 paradas** | ❌ No | < 0.5 s | No prometer |

---

## 💼 Cláusula Propuesta (12 Párrafos)

**Puntos principales:**

1. **PROMESA**: Ruta óptima para viajes ≤ 10 paradas
2. **DEFINICIÓN**: Óptima = visita 1×, minimiza distancia, certificada
3. **CONDICIONES**: ≤10 (garantía), 11-15 (heurística), >15 (RT)
4. **TIEMPO**: < 10 segundos para ≤ 10 paradas
5. **CERTIFICACIÓN**: Ruta + distancia + certificado verificable
6. **PENALIDAD**: 2% crédito + 5% si incumple
7. **EXCEPCIONES**: Coordenadas inexactas, mantenimiento, infraestructura
8. **REQUISITOS**: GPS ≥ 10 m precisión
9. **TARIFAS**: Base + 2% add-on por garantía
10. **MONITOREO**: Trimestral (meta 99%)
11. **DURACIÓN**: Revisión anual, renegociar si cambian supuestos
12. **DISPUTA**: Cliente valida con solver independiente

---

## 🔧 Cómo Usar

### **Ejecutar todo (recomendado):**
1. Abre JupyterLab: http://localhost:8888/lab
2. Haz clic en **ESCENARIO_B.ipynb**
3. Menú: **Run → Run All Cells**
4. Espera: ~30 segundos (SIN benchmark de cálculo largo)

### **Ejecutar celda por celda:**
1. Selecciona una celda
2. Presiona **Shift + Enter**
3. Mira el resultado

---

## 📊 Datos que Genera

1. **Tabla de benchmark** (resultados reales del lab)
2. **Tabla de decisión** (qué prometer según tamaño)
3. **CLÁUSULA CONTRACTUAL** completa (12 párrafos legalistas)
4. **Análisis de riesgos** (7 riesgos + mitigaciones)
5. **Respuesta matizada al cliente** (win-win)
6. **Resumen ejecutivo** (hoja de ruta para informe)

---

## 📝 Para Tu Informe (≤ 3 páginas)

### **Página 1: ¿Pueden prometer ruta óptima?** (0.5 pág)
- Respuesta: Sí, con límites (≤ 10 paradas)
- Dato clave: Held-Karp tarda 0.0072s en n=10, 0.0676s en n=12
- Conclusión: Umbral de 10 paradas es matemáticamente seguro

### **Página 2: Cláusula propuesta** (1.5 pág)
- Incluye puntos 1-6 de la cláusula
- Qué protege al cliente
- Qué protege al negocio

### **Página 3: Decisiones + Riesgos + Conclusión** (1 pág)
- Umbral: 10 paradas (máximo 10 segundos de cálculo)
- Tarifa: +2% por cliente con SLA de optimalidad
- Monitoreo: Trimestral con meta 99%
- 3 riesgos principales
- Conclusión: Respuesta matizada, defensible, escalable

---

## ✅ Checklist

- [ ] Abrir JupyterLab en http://localhost:8888/lab
- [ ] Localizar ESCENARIO_B.ipynb
- [ ] Ejecutar todos los pasos (Run All Cells)
- [ ] Ver tabla de benchmark
- [ ] Ver tabla de decisión
- [ ] Revisar CLÁUSULA CONTRACTUAL
- [ ] Leer análisis de riesgos
- [ ] Leer respuesta al cliente
- [ ] Copiar contenido para informe
- [ ] Preparar exposición (12 min)

---

## 🎓 Conexión con el Laboratorio

**Datos usados en el notebook:**

```
Fuente: make decision-lab + python -m np_lab.bench tsp 6 7 8 9 10 11 12

Brute Force (n=10):        6.68 segundos ✅
Held-Karp (n=10):          0.0072 segundos ✅
Held-Karp (n=12):          0.0676 segundos ✅
Brute Force (n=11):        TIMEOUT (> 10s) ❌

→ Decisión: Usar Held-Karp para n ≤ 10
→ Decisión: Usar Heurística para n > 10
```

---

**¿Listo?** 
1. Abre http://localhost:8888/lab
2. Haz clic en ESCENARIO_B.ipynb
3. Run → Run All Cells
4. ¡Comienza a escribir tu informe! 📝
