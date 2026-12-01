# 📚 Escenarios Disponibles (A, B, C, D)

**Elige UNO y responde en informe ≤ 3 páginas + 12 min exposición**

---

## ✅ Escenario A: Crecimiento (Ya existe)

**Pregunta:** La flota crece 10× y los viajes pasan de 8 a 40 paradas. ¿Qué cambia en la política de selección, qué calidad prometen y cuánto cuesta?

**Acceso:** 
- Notebook: [ESCENARIO_A.ipynb]() (crear si no existe)
- Guía: [ACCESO_ESCENARIO_A.md]()

**Respuesta clave:**
- n ≤ 8: Brute Force (garantía total)
- n = 9-15: Held-Karp (garantía DP)
- n = 16-30: NN + 2-opt (heurística, gap ≤ 5%)
- n > 30: Metaheurística (simulated annealing, gap ≤ 10%)

---

## ✅ Escenario B: Garantía Contractual (NUEVO)

**Pregunta:** Un cliente exige «ruta óptima garantizada». ¿Pueden prometerlo? ¿Con qué condiciones de tamaño y tiempo? ¿Qué cláusula propondrían?

**Acceso:** 
- Notebook: [ESCENARIO_B.ipynb](https://github.com/randUSFQ/PFTeoriaC1/blob/main/logistpulse-proyecto-final/base/lakehouse/notebooks/ESCENARIO_B.ipynb)
- Guía: [ACCESO_ESCENARIO_B.md](https://github.com/randUSFQ/PFTeoriaC1/blob/main/logistpulse-proyecto-final/deberes/teoria-computacion/ACCESO_ESCENARIO_B.md)

**Respuesta clave:**
- ✅ **SÍ, prometer óptimo para n ≤ 10 paradas**
  - Held-Karp tarda 0.0072s
  - Tiempo total < 10s garantizado
  
- ❓ **QUIZÁ, con condiciones para n = 11-15**
  - Usar heurística (NN + 2-opt)
  - Gap ≤ 3%
  - Mencionar T&C
  
- ❌ **NO para n > 15**
  - Tiempo impredecible
  - Calidad degradada

**Cláusula (12 puntos):**
1. Promesa de óptimo para ≤ 10 paradas
2. Definición de óptimo (visitación 1×, minimiza distancia)
3. Condiciones por tamaño
4. Tiempo máximo (< 10s)
5. Certificación + verificador
6. Penalidad (2% crédito + 5% si incumple)
7. Excepciones (coords inexactas, mantenimiento)
8. Requisitos GPS (≥ 10m precisión)
9. Tarifa (+2% add-on)
10. Monitoreo (trimestral, 99% SLA)
11. Duración (revisión anual)
12. Disputa (cliente valida con solver independiente)

**Tarifa:** Base + 2% | **SLA:** 99% trimestral | **Revisión:** Anual

---

## ✅ Escenario C: Comprar vs Construir (NUEVO)

**Pregunta:** Un proveedor ofrece un servicio de optimización de rutas. ¿Comprar el servicio externo o mantener nuestro solver interno?

**Acceso:** 
- Notebook: [ESCENARIO_C.ipynb](https://github.com/randUSFQ/PFTeoriaC1/blob/main/logistpulse-proyecto-final/base/lakehouse/notebooks/ESCENARIO_C.ipynb)
- Guía: [ACCESO_ESCENARIO_C.md](https://github.com/randUSFQ/PFTeoriaC1/blob/main/logistpulse-proyecto-final/deberes/teoria-computacion/ACCESO_ESCENARIO_C.md)

**Respuesta clave:**
- 💰 **In-House:** USD 6K/mes (1 dev + infra) = USD 72K/año
- 🔗 **Outsource:** USD 10K/mes (SaaS) = USD 120K/año
- 💵 **Ahorro:** USD 48K/año con In-House

| Factor | In-House | Outsource | Ganador |
|--------|----------|-----------|--------|
| Costo | USD 6K/mes | USD 10K/mes | In-House |
| Control | 100% | Limitado | In-House |
| SLA | 97% | 99.9% | Outsource |
| Escala | Lenta (1 dev) | Rápida (elástica) | Outsource |
| IP propia | Sí | No | In-House |
| **Score** | 5 puntos | 5 puntos | **EMPATE** |

**Decisión:**
- 🎯 **Ahora:** Mantener In-House (es 40-50% más barato)
- ⚡ **Trigger:** Si viajes promedio sube a n > 20
  - Held-Karp tarda > 1 segundo
  - Heurística pura pierde garantía
  - Outsource se justifica económicamente
  
- 🛡️ **Siempre conservar:**
  - Verificador V (nuestro, auditado)
  - Benchmarks internos
  - Código base actualizado (fallback)

**Estrategia Hybrid:**
| Fase | Período | Acción |
|------|---------|--------|
| **1** | Ahora-12 meses | Mantener In-House, mejorar docs |
| **2** | 12-24 meses | Evaluar Outsource en 10% tráfico si n > 15 |
| **3** | Mes 24+ | Decidir: si n > 20, comprar; si no, mantener |

---

## ✅ Escenario D: Cadena (Implementar)

**Pregunta:** Con `make cadena`, ¿en qué etapa invierten primero para bajar los fallidos totales?

**Acceso:** Ejecutar comando
```bash
make cadena  # Muestra: inventario → pedidos → reposición → packing → delivery
```

**Respuesta clave:** (Por completar con ejecución del lab)

---

## 🎯 Cómo Elegir

| Preferencia | Escenario |
|-------------|-----------|
| Scaling y políticas | **A (Crecimiento)** |
| Contrato con cliente | **B (Garantía)** |
| Decisión financiera | **C (Comprar vs Construir)** |
| Cadena de valor | **D (Cadena)** |

---

## 📋 Pasos para Tu Informe

### 1. Elige UNO (A, B, C o D)
### 2. Abre el notebook en JupyterLab
   ```
   http://localhost:8888/lab → ESCENARIO_X.ipynb
   ```

### 3. Ejecuta Run → Run All Cells (~30 seg)

### 4. Escribe informe (≤ 3 páginas)
   - **Página 1:** Contexto + pregunta central
   - **Página 2:** Análisis principal (tabla + datos)
   - **Página 3:** Decisión + riesgos + plan

### 5. Prepara exposición (12 min)
   - Resumen del escenario
   - Criterios de decisión
   - Recomendación + justificación
   - 1-2 preguntas que esperes

---

## ✅ Checklist

- [ ] Leí `HOJA_DE_ACCIONES.md`
- [ ] Ejecuté `make test-teoria` (186 pruebas verdes)
- [ ] Ejecuté `make decision-lab` (vi tabla de impacto)
- [ ] Elegí UN escenario (A, B, C o D)
- [ ] Abrí notebook en JupyterLab
- [ ] Ejecuté Run All Cells
- [ ] Escribí informe (3 páginas máx)
- [ ] Preparé exposición (12 min)
- [ ] Incluí 1 dato numérico en cada decisión clave

---

## 🎓 Conexión con el Laboratorio

Todos los escenarios usan datos reales de:

```
make test-teoria          → 186 pruebas verdes
make decision-lab         → 4 escenarios de impacto en KPI
python -m np_lab.bench tsp 6 7 8 9 10 11 12  → Tabla de tiempos
make autonomia            → Nivel 1 vs Nivel 2 (decisión)
make cadena               → Inventario → Delivery
```

---

## 📝 Formato de Entrega

**Por cada escenario:**

1. **Informe** (PDF o MD, ≤ 3 páginas)
   - Pregunta central
   - Análisis con 3-5 datos numéricos
   - Decisión justificada
   - Riesgos + mitigación
   - Plan de acción

2. **Exposición** (12 min exactos)
   - Diapositivas (1 mensaje por slide)
   - Demostración en vivo (si aplica)
   - Q&A (preguntas preparadas)

3. **Validación de IA**
   - Declaración de uso (si se usó GitHub Copilot)
   - Qué hizo IA vs qué hicieron ustedes

---

**¿Listo?** Elige escenario y ejecuta. 🚀
