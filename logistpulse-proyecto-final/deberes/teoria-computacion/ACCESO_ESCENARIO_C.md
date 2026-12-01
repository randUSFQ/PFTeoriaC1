# 📓 ESCENARIO C - Comprar vs Construir

## 🚀 Paso 1: Abrir JupyterLab

```
http://localhost:8888/lab
```

---

## 📂 Paso 2: Localizar el Notebook

En el panel izquierdo, busca:

```
📁 Raíz
  └─ 📄 ESCENARIO_C.ipynb
```

---

## 🎯 Pregunta Central

**"Un proveedor ofrece un servicio de optimización de rutas. ¿Comprar el servicio o mantener nuestro solver interno?"**

---

## 📖 Contenido (6 Pasos)

| Paso | Qué hace | Output |
|------|----------|--------|
| **1** | Setup (imports básicos) | ✅ Listo |
| **2** | Matriz comparativa (In-House vs Outsource) | Tabla 10×3 con scoring |
| **3** | Análisis financiero (punto de equilibrio) | Gráfico de costos a 5 años |
| **4** | Matriz de riesgos | 6 riesgos con mitigaciones |
| **5** | Estrategia Hybrid (fases) | Plan 3 fases con triggers |
| **6** | Cláusula contractual + Conclusión | Respuesta matizada + decisión |

---

## 💼 Respuesta Recomendada

### **Hoy: Mantener In-House**

| Aspecto | In-House | Outsource | Veredicto |
|---------|----------|-----------|----------|
| **Costo anual** | USD 72K | USD 120K | ✅ In-House |
| **Control** | 100% | Limitado | ✅ In-House |
| **Escalabilidad** | Lenta | Rápida | ✅ Outsource |
| **SLA** | 97% | 99.5% | ✅ Outsource |
| **IP propia** | Sí | No | ✅ In-House |

**Score:** In-House 5 | Outsource 5 → **EMPATE** (decisión por costo)

### **Criterios para cambiar a Outsource**

| Trigger | Acción |
|---------|--------|
| Viaje promedio n > 20 paradas | Evaluar Outsource |
| SLA in-house < 95% | Evaluar Outsource |
| Cliente exige 99.9% garantizado | Negociar + Outsource |
| Escala > 100 viajes/día | Plan de Hybrid |

---

## 📊 Análisis Financiero

### Punto de Equilibrio (Break-even)

```
Mes 0:    In-House USD 0      | Outsource USD 30K (setup)
Mes 12:   In-House USD 72K    | Outsource USD 150K
Mes 24:   In-House USD 144K   | Outsource USD 270K
Mes 60:   In-House USD 360K   | Outsource USD 630K

→ In-House siempre más barato (USD 270K de ahorro en 5 años)
```

### Break-even: NUNCA (a menos que escalen)

Si viajes promedio sube a n > 20:
- Held-Karp tarda > 1 segundo
- Heurística pura (NN + 2-opt) ya no garantiza calidad
- **En ese caso:** Outsource se paga solo (cost of downtime es mayor)

---

## ⚠️ Riesgos

### Si Compran (Outsource)
- Vendor lock-in → Cláusula de exit (60 días)
- Pérdida de control → Verificador V siempre nuestro
- Retraso innovación → Usar su roadmap + proponer features

### Si Mantienen (In-House)
- Dependencia técnica → Documentación + 2º dev
- Retraso vs mercado → Priorizar ROI
- Escala > n=15 → Plan de migración

---

## 🎯 Estrategia Hybrid Recomendada

### **Fase 1: Ahora (Meses 1-12) - Mantener In-House**
✅ Viajes promedio n=8 (Held-Karp es rápido)
- Mantener solver (USD 6K/mes)
- Mejorar docs + verificador V
- Medir SLA cada trimestre

### **Fase 2: Evaluar (Meses 12-24)**
⚡ **Trigger:** Si n > 15, O SLA < 95%, O cliente demanda 99.9%
- Pilotar servicio externo en 10% tráfico
- Comparar costos vs calidad
- Evaluar cláusulas de exit

### **Fase 3: Decidir (Mes 24+)**
🎯 **Cambiar a Outsource si:**
1. Viajes promedio ≥ 20 paradas
2. SLA demanded > 99%
3. Contrato OK'd por legal

---

## 💼 Cláusula Contractual (Si Compran)

### Puntos Críticos

1. **Garantía de optimalidad**
   - n ≤ 10: óptimo garantizado
   - n > 10: gap máx 5% con certificado

2. **SLA de disponibilidad**
   - 99.9% uptime (3.6 h/mes)
   - 2 s p99 latencia
   - Penalty: 1% crédito por cada 0.1% por debajo

3. **Data & Portabilidad**
   - Datos en formato estándar (JSON)
   - Acceso API de lectura 24/7
   - Exit: 60 días, all-data export
   - Sin cargo si vendor cambia T&C

4. **Auditoría**
   - Logs de últimos 90 días
   - Benchmarks mensuales vs nuestro solver
   - Comparación de brechas

5. **Precio & Escalado**
   - Fijo USD 10K/mes por 3 años
   - Cap: +5% anual máximo
   - Descuento: -10% si > 100 viajes/día

6. **Falla del Vendor**
   - Notificación en 24 h si SLA incumplido
   - Recuperación en 48 h
   - Exit sin penalidad si > 1 semana falla

### Qué NUNCA aceptar
❌ Cambios unilaterales de T&C
❌ Sin derecho a auditoría
❌ Sin cláusula de exit
❌ Garantía sin certificado verificable

---

## 🔧 Cómo Usar

### **Ejecutar todo (recomendado):**
1. Abre JupyterLab: http://localhost:8888/lab
2. Haz clic en **ESCENARIO_C.ipynb**
3. Menú: **Run → Run All Cells**
4. Espera: ~15 segundos

### **Ejecutar celda por celda:**
1. Selecciona una celda
2. Presiona **Shift + Enter**
3. Mira el resultado

---

## 📊 Datos que Genera

1. **Tabla comparativa** (In-House vs Outsource, 10 criterios)
2. **Análisis financiero** (costos acumulados a 5 años)
3. **Matriz de riesgos** (6 riesgos, probabilidad, impacto, mitigación)
4. **Estrategia Hybrid** (3 fases con triggers)
5. **Cláusula contractual** (si deciden comprar más tarde)
6. **Recomendación ejecutiva** (decisión + plan de acción)

---

## 📝 Para Tu Informe (≤ 3 páginas)

### **Página 1: Análisis Financiero** (0.5 pág)
- Tabla: In-House USD 6K/mes vs Outsource USD 10K/mes
- Dato clave: USD 48K de ahorro/año en 5 años
- Conclusión: No comprar (es más caro sin escala)

### **Página 2: Estrategia Hybrid + Riesgos** (1.5 pág)
- Fases: Mantener ahora, evaluar en mes 12, decidir en mes 24
- Triggers: n > 20, SLA < 95%, cliente exige 99.9%
- Qué conservar: Verificador V + benchmarks internos + código base
- 3 riesgos principales y mitigación

### **Página 3: Decisión + Cláusulas** (1 pág)
- Respuesta: Mantener In-House (por ahora)
- Plan: Estar listo para Outsource si escala
- Cláusulas críticas: Exit, auditoría, SLA, certificado verificable
- Conclusión: Decisión flexible, dependiente de n y SLA

---

## ✅ Checklist

- [ ] Abrir JupyterLab en http://localhost:8888/lab
- [ ] Localizar ESCENARIO_C.ipynb
- [ ] Ejecutar todos los pasos (Run All Cells)
- [ ] Ver tabla comparativa
- [ ] Ver análisis financiero
- [ ] Revisar matriz de riesgos
- [ ] Revisar estrategia Hybrid
- [ ] Revisar cláusulas contractuales
- [ ] Copiar contenido para informe
- [ ] Preparar exposición (12 min)

---

## 🎓 Conexión con el Laboratorio

**Datos base del notebook:**

```
De HOJA_DE_ACCIONES.md:
- Paso 2: make bench tsp → Held-Karp 0.0072s (n=10), 0.0676s (n=12)
- Paso 3: make decision-lab → 4 escenarios de impacto
- Paso 4: make autonomia → Comparación de niveles

Conclusion: 
- In-House viable para n ≤ 15 (costo + control)
- Outsource necesario si n > 20 (escala + SLA)
- Hybrid: mejor de ambos mundos
```

---

## 🎯 Pregunta clave que el notebook responde

**¿Comprar servicios de optimización de rutas externos?**

✅ **Respuesta:** Mantener In-House (por ahora)
- Ahorro: USD 48K/año
- Control: IP propia 100%
- Plan: Evaluar Outsource si n > 20

⚡ **Trigger:** Cuando viajes promedio suba a 20+ paradas
- En ese caso: Held-Karp se vuelve lento (> 1s)
- Heurística pura pierde garantía
- Outsource se justifica económicamente

---

**¿Listo?** 
1. Abre http://localhost:8888/lab
2. Haz clic en ESCENARIO_C.ipynb
3. Run → Run All Cells
4. ¡Comienza a escribir tu informe! 📝
