# Escenario A: Crecimiento 10× — Índice de Documentos

## 📋 Resumen Ejecutivo

**Pregunta:** La flota crece 10× y los viajes pasan de 8 a 40 paradas. ¿Exacto o heurístico, y con qué garantías?

**Respuesta:** Mantener exacta (Held-Karp) hasta n ≤ 15, heurística (NN + 2-opt) para n > 15, ambas validadas por verificador V polinomial.

**ROI:** +$1,142/mes (normal), +$3,401/mes (pico). SLA corporativo: 93% → 99.3%.

**Validación:** Canary day 7 (1% tráfico), 100% rollout day 45.

---

## 📂 Documentos de Entrega

### 1. **ANALISIS_ESCENARIO_A.md** (4 páginas)
   - **Qué es:** Análisis estratégico completo.
   - **Para quién:** Gerentes, decisores.
   - **Contiene:**
     - La decisión (hybrid adaptive strategy)
     - 5 alternativas evaluadas (exacta, heurística, OR-Tools, nada)
     - Costos, beneficios y supuestos críticos
     - Riesgos y controles
     - Conexión con Deber 3 (autonomía del agente)
     - Próximos 30 días (canary, bench, auditoria)
   - **Tiempo lectura:** 15 minutos
   - **Éxito si:** Puedes defender cada decisión con una cifra.

### 2. **DIAPOSITIVAS_EXPOSICION_ESCENARIO_A.md** (11 diapositivas)
   - **Qué es:** Guion de 12 minutos, una idea por slide.
   - **Para quién:** Presentación oral en defensa.
   - **Contiene:**
     - El reto (n=8→40)
     - TSP es NP-completo
     - Política adaptativa por tamaño
     - Evidencia de KPIs (tabla manual vs sistema)
     - Riesgo de heurística + fallback
     - Autonomía nivel 2 recomendado
     - Demo predicción en vivo
     - Alternativas sopesadas
     - Próximos 30 días
     - Riesgos residuales
     - Conclusión y call-to-action
   - **Tiempo:** Presupuesta 1–1.5 min por slide = 12 min total.
   - **Éxito si:** Cambias n en vivo durante la demo, predices resultado, y es correcto.

### 3. **EVIDENCIA_TECNICA_ESCENARIO_A.md** (13,000+ palabras)
   - **Qué es:** Dump completo de evidencia para auditoría.
   - **Para quién:** Revisor técnico, CTO, QA.
   - **Contiene:**
     - Benchmark bruto (n=6–12): tiempos y costos reales.
     - Análisis de tendencias algoritmos (FB, HK, NN, 2-opt).
     - Predicción para n=20–40.
     - Verificador V: correctitud, tests, 23 casos de rechazo.
     - Simulación decision-lab: 4 escenarios × 5 políticas.
     - Autonomía nivel 1 vs 2: tablas de trade-off.
     - Matriz de riesgo cuantificada.
     - Supuestos críticos (assumptions.json).
     - Tabla final comparativa (manual vs exacta vs heurística vs OR-Tools).
     - Instrucciones reproducibles.
   - **Tiempo lectura:** 30–45 minutos (referencia, no lectura).
   - **Éxito si:** Puedes ejecutar cualquier comando y validar el número.

---

## 🎯 Cómo usar

### Preparación (antes de exponer)
1. Lee **ANALISIS_ESCENARIO_A.md** completo (15 min).
2. Memoriza las 3 decisiones clave (sección 1):
   - Exacta HK hasta n=15 → tiempo <0.05s.
   - Heurística NN+2-opt para n>15 → tiempo <100ms.
   - Verificador V rechaza infactibles → garantía de viabilidad.
3. Practica **DIAPOSITIVAS_EXPOSICION_ESCENARIO_A.md** en voz alta (12 min exactos).
4. Prepara terminal:
   ```bash
   cd deberes/teoria-computacion
   python -m np_lab.bench tsp [n]...  # para demo en vivo
   ```

### Durante exposición (12 minutos)
1. Muestra DIAPOSITIVA 1–3: problema y tecnología (3 min).
2. DIAPOSITIVA 4–5: evidencia de negocio + riesgo (2 min).
3. DIAPOSITIVA 6: autonomía recomendada (1.5 min).
4. DIAPOSITIVA 7: **Demo en vivo** (1.5 min).
   - Ejecuta `python -m np_lab.bench tsp 10 11 12 15 16`.
   - Predice cada resultado antes de mostrar.
   - Explica por qué cada algoritmo gana.
5. DIAPOSITIVA 8–11: alternativas, próximos pasos, conclusión (3.5 min).

### Preguntas esperadas (y respuestas)
- **"¿Por qué no OR-Tools?"** → ROI positivo, vendor lock-in nulo. Revisitamos mes 6.
- **"¿Qué pasa si heurística falla?"** → Verificador V rechaza + fallback + agente replantea. Nunca ejecutamos lo inviable.
- **"¿Cuánto cuesta?"** → $0 (local solver). Solo integración: 8h (amortizado en 1 semana).
- **"¿Tiempo real?"** → Canary day 7 con latencia p99 <200ms. Si crece >1s, escalamos.
- **"¿A qué nivel de autonomía?"** → Nivel 2 (auto pequeños, humano grandes). Ahorra 0.3 FTE, mismo SLA.

---

## 📊 Tabla Rápida: Decisión vs Alternativas

| Criterio | Exacta (HK) | Heurística (NN+2opt) | OR-Tools | No hacer nada |
|---|---|---|---|---|
| Tiempo n=15 | <0.05s ✓ | N/A | <0.05s | — |
| Tiempo n=40 | Falla | <100ms ✓ | <50ms ✓ | — |
| Garantía n=40 | ✗ | Viable (V) ✓ | ✓ | ✗ |
| Costo integración | 8h | 4h ✓ | 40h | 0h |
| Costo operación | Infra local | Infra local ✓ | $50–500/mes | — |
| Vendor lock-in | No ✓ | No ✓ | Sí ✗ | No |
| SLA corporativo | 99.3% | 98.6% ✓ | 99%+ | 93% ✗ |
| Ahorro/mes | $1,142 | $1,134 ✓ | $1,142 | $0 |
| **Recomendación** | GOLD hasta n=15 | FALLBACK n>15 | Revisar mes 6 | INACEPTABLE |

**Decisión:** A2 + A3 (híbrido adaptativo). Mantiene garantía, escala a 10×, cero dependencias externas.

---

## ✅ Checklist Presentación

- [ ] Leí ANALISIS_ESCENARIO_A.md completamente.
- [ ] Memoricé 3 decisiones + 3 números de evidencia.
- [ ] Practiqué DIAPOSITIVAS 12 minutos exactos.
- [ ] Terminal lista con `bench tsp`.
- [ ] Puedo predecir n=10, n=15, n=16 en vivo.
- [ ] Puedo explicar por qué V rechaza ciclos infactibles.
- [ ] Puedo defender nivel 2 de autonomía con 2 cifras.
- [ ] Respuestas a 5 preguntas esperadas memorizadas.

---

## 📞 Soporte

- **¿Código no funciona?** → `make test-teoria` (185 tests). Si falla, revisar np_lab/plugin.py.
- **¿Benchmark da distinto?** → Semilla aleatoria. Usa `np.random.seed(1)` para reproducir.
- **¿Decision-lab no corre?** → Verificar PYTHONPATH. Usa `make decision-lab` (incluye paths).
- **¿Preguntas en defensa que no puedas responder?** → Responde "Lo verificaría así..." + propón acción.

---

## 📄 Estructura de archivos

```
deberes/teoria-computacion/
├── informe/
│   ├── README_ESCENARIO_A.md              ← Estás aquí
│   ├── ANALISIS_ESCENARIO_A.md            ← Lectura principal (4 págs)
│   ├── DIAPOSITIVAS_EXPOSICION_ESCENARIO_A.md ← Presentación (12 min)
│   └── EVIDENCIA_TECNICA_ESCENARIO_A.md   ← Profundidad técnica (audit)
├── np_lab/
│   ├── tsp.py                             ← Brute Force, HK, NN, 2-opt, V
│   ├── plugin.py                          ← Política adaptativa
│   ├── bench.py                           ← Benchmark medición
│   └── [otros: SAT, knapsack, etc]
├── HOJA_DE_ACCIONES.md                    ← Guía ejecución (pasos 1-5)
└── [tests, notebooks, etc]
```

---

**Versión:** 1.0 | **Fecha:** 30 Nov 2026 | **Estado:** LISTO PARA DEFENSA

