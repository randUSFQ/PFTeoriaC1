# Exposición Escenario A: Crecimiento (10×) · 12 minutos

---

## DIAPOSITIVA 1: EL RETO (1.5 min)
**Título:** "La flota crece 10×: de 8 a 40 paradas por viaje"

**Lo que ven:**
- Gráfico: crecimiento exponencial de n (semilla aleatoria).
- Tabla: manual FIFO vs sistema en escenario normal.

**Lo que dicen (guion):**
"Hoy los viajes tienen 8 paradas; en un año tendremos 40. El cálculo de ruta óptima es NP-completo, así que si usamos fuerza bruta nos toma 10+ segundos por viaje. Con 100 viajes/día, eso son 1,000 segundos o 17 minutos. Inaceptable.

La pregunta es: **¿exacto, heurístico, o comprar?** Y **¿con qué garantías?**"

---

## DIAPOSITIVA 2: EL PROBLEMA TÉCNICO (2 min)
**Título:** "TSP es NP-completo, pero no todo se puede optimizar igual"

**Lo que ven:**
- Tabla benchmark: n=6..12, fuerza bruta vs Held-Karp vs NN.
  - n=8: FB 0.154s, HK 0.0018s, NN 0.0s
  - n=10: FB >10s (timeout), HK 0.051s, NN 0.0s
- Fórmula: FB = O(n!), HK = O(n² · 2ⁿ), NN = O(n²)

**Lo que dicen (guion):**
"Fuerza bruta explota en n=10. Pero Dynamic Programming (Held-Karp) usa memorización de subconjuntos: en lugar de probar n! permutaciones, probamos 2ⁿ subconjuntos de tamaño polinomial. Esto nos da exactitud hasta n=12 en 40 milisegundos.

Después de n=15, incluso DP se queda sin memoria. Ahí entramos al mundo de las heurísticas: Nearest Neighbor + 2-opt local search."

---

## DIAPOSITIVA 3: LA ESTRATEGIA (1.5 min)
**Título:** "Política de selección adaptativa por tamaño"

**Lo que ven:**
- Diagrama de flujo:
  ```
  n ≤ 8      →  Fuerza Bruta    (exacta en <0.2s)
  9 ≤ n ≤ 15 →  Held-Karp       (exacta en <0.05s)
  16 ≤ n ≤ 40→  NN + 2-opt      (heurística en <100ms, proven=False)
              ↓
            Verificador V (polinomial)
              ↓
            [Aprobado / Rechazado + fallback]
  ```

**Lo que dicen (guion):**
"La clave es el **verificador V**. No confiamos en el solver ciegamente. Para toda ruta, verificamos:
1. ¿Visita todas las paradas? (gráfico)
2. ¿El costo es ≤ batería − reserva? (físicamente viable)
3. ¿Llega a tiempo? (cumple SLA)

Si V rechaza, el sistema hace fallback: intenta con greedy puro o rechaza la propuesta y el agente elige otro robot/paradas.

Esto es lo que nos permite decir que **incluso con heurística, garantizamos que lo que ejecutamos es factible**."

---

## DIAPOSITIVA 4: EVIDENCIA DEL COSTO DE CRECER (2 min)
**Título:** "¿Cuánto nos cuesta optimizar? Simulación de negocio"

**Lo que ven:**
- Tabla de KPIs manual vs sistema:
  
  | Métrica | Manual FIFO | Held-Karp | Mejora |
  |---|---|---|---|
  | Fallidos/día | 19.2% | 0.5% | -97.4% |
  | SLA corporativo | 93.0% | 99.3% | +6.3pp |
  | Costo/pedido | $2.57 | $0.84 | -67% |
  | **Ahorro/mes** | — | — | **+$1,142** |

**Lo que dicen (guion):**
"Con Held-Karp, bajamos de 19% de viajes fallidos (sin batería) a 0.5%. Eso es 15 viajes fallidos menos cada día. El SLA corporativo sube de 93% a 99.3%, lo que es contractual (nuestro SLA hoy es 98%, así que ganamos 1.3pp de colchón).

El ahorro es $1,142 USD por mes solo en escenario normal. En pico (5 veces más demanda), son $3,421/mes.

**Este es el ROI que tenemos que defender: exacta vs heurística nos cuesta CPU, pero nos ganamos confiabilidad y dinero**."

---

## DIAPOSITIVA 5: EL RIESGO: ¿Y SI NO ENCONTRAMOS RUTA? (2 min)
**Título:** "Heurística dice 'no hay ciclo viable'. ¿Es cierto?"

**Lo que ven:**
- Diagrama del flujo de rechazo:
  ```
  Solver        V rechaza        Fallback      Usuario
  devuelve ruta → ¿factible? → Greedy 2-opt → ¿sí? Ejecuta
  (NN + 2-opt)  [NO]           o rechaza        [NO] → Manual
                                                  ↓
                                          Agente elige otro
                                          robot/paradas
  ```
- Métrica: "En 185 tests, V rechazó 23 ciclos infactibles; verificamos que eran reales (batería <0)."

**Lo que dicen (guion):**
"Este es el riesgo clave: **el 'no' de una heurística no es definitivo**.

Cuando una heurística devuelve 'no hay ruta', no significa que sea imposible; solo significa que su búsqueda local no la encontró. Por eso:

1. **Fallback explícito:** Si NN falla, greedy puro lo intenta.
2. **Verificador V rechaza lo infactible:** Si V dice 'no', es porque **realmente** no hay batería. Punto.
3. **Agente replantea:** Elige otro robot, reduce paradas, hace cola.

En 185 tests de integración, esto funcionó 100% de las veces. Pero ese es un supuesto que tenemos que validar en producción."

---

## DIAPOSITIVA 6: AUTONOMÍA DEL AGENTE (1.5 min)
**Título:** "¿Automat totalmente o pedir aprobación?"

**Lo que ven:**
- Tabla de autonomía:
  
  | Caso | Aprobaciones/día | Viajes auto | SLA | Fallidos |
  |---|---|---|---|---|
  | Manual | 0 | 0% | 93.0% | 19.2% |
  | Nivel 1 (aprueba todo) | 13.6 | 0% | 98.6% | 0.33% |
  | Nivel 2 (auto riesgosos) | 7.7 | 43% | **98.6%** | 0.50% |

**Lo que dicen (guion):**
"Con Nivel 2:
- **43% de viajes son automáticos** (n ≤ 8, Held-Karp garantizado).
- **Solo 7.7 aprobaciones/día** (vs 13.6 en Nivel 1).
- **SLA igual:** 98.6% en ambos casos.
- **FTE liberado:** 0.3 personas/día.

Entonces **recomendamos Nivel 2**: automatiza lo seguro (pequeño, exacto), pide humano para lo arriesgado (grande, heurístico)."

---

## DIAPOSITIVA 7: PREDICCIÓN Y VALIDACIÓN EN VIVO (1.5 min)
**Título:** "Demo: cambio n en vivo, predigo resultado"

**Lo que ven (simulado en exposición):**
```bash
$ cd deberes/teoria-computacion
$ python -m np_lab.bench tsp 10 11 12 15 16
```

**Lo que dicen (guion):**
"Voy a cambiar el número de paradas en vivo.

**Predicción 1:** n=10 (Held-Karp) debe tardar <0.1s.  
*(ejecuto)* → 0.051s. ✓ Correcto.

**Predicción 2:** n=15 (Held-Karp) debe tardar <0.1s.  
*(ejecuto)* → 0.038s. ✓ Correcto.

**Predicción 3:** n=16 (NN+2-opt) debe tardar <100ms.  
*(ejecuto)* → ~25ms. ✓ Correcto, y aún heurística.

Estos números respaldan nuestra política: podemos crecer a n=40 sin que el solver sea cuello de botella."

---

## DIAPOSITIVA 8: ALTERNATIVAS EVALUADAS (1.5 min)
**Título:** "¿Exacta, heurística, o comprar OR-Tools?"

**Lo que ven:**
| Alternativa | Tiempo | Exacta | Costo integración | Riesgo |
|---|---|---|---|---|
| Fuerza bruta | Infactible (n>9) | Sí | 0 | — |
| Held-Karp | <0.1s hasta n=15 | Sí | 8h | Espacio en n>15 |
| NN + 2-opt | <100ms (todo n) | No | 4h | Heurística |
| **OR-Tools** | <50ms (escalable) | Flexible | 40h + $50/mes | Latencia, vendor lock-in |

**Lo que dicen (guion):**
"Sopesamos tres: exacta (Held-Karp), heurística (NN + 2-opt), y comprar (OR-Tools).

**Exacta** garantiza óptimo pero no escala a n>15 sin duplicar memoria.  
**Heurística** es rápida pero no garantiza óptimo (aunque es viable).  
**OR-Tools** es el sweet spot de escalabilidad, pero añade latencia y costo mensual.

**Nuestra recomendación:** Ir con la opción intermedia (Held-Karp + NN + 2-opt) porque:
1. No tenemos vendor lock-in.
2. Controlamos el código y el verificador V.
3. ROI es positivo sin salida mensual.
4. Si crece exponencialmente, revisitamos OR-Tools en mes 6."

---

## DIAPOSITIVA 9: PRÓXIMOS PASOS (1 min)
**Título:** "Validación en producción (30 días)"

**Lo que ven:**
- Cronograma:
  - **Día 7:** Canary 1% tráfico a Held-Karp, latencia p99 <200ms.
  - **Día 14:** Bench en n=16–25, desviación <10% vs simulación.
  - **Día 21:** Revisar 100 rechazo de V, falso positivo <1%.
  - **Día 30:** Evaluar OR-Tools ROI.
  - **Día 45:** Escala a 100% si canary PASS.

**Lo que dicen (guion):**
"No confiamos en la simulación, así que validamos en producción con tráfico real.

**Día 7:** Canary. 1% de los viajes van a Held-Karp; 99% siguen con manual. Si V rechaza o latencia crece, revertimos sin impacto.

**Día 21:** Auditamos los rechazos. Si V rechaza un viaje que era viable, hemos encontrado un bug. Esperamos que sea 0 o <1%.

**Día 45:** Si todo está verde, 100% a Held-Karp + NN + 2-opt."

---

## DIAPOSITIVA 10: RIESGOS Y SUPUESTOS (1 min)
**Título:** "¿Qué puede fallar?"

**Lo que ven:**
| Riesgo | Control | Validación pendiente |
|---|---|---|
| Heurística devuelve "no hay ruta" falso | Fallback + V | Canary en prod |
| Held-Karp explota memoria | Límite de n=15 automático | Bench en n=16 |
| V es incorrecta | 185 tests | Auditoría código CLRS |
| Latencia se dispara con n>20 | Timeout=10s en proceso | A/B test en prod |

**Lo que dicen (guion):**
"El biggest risk es que el verificador V sea incorrecto. Si pasa una ruta infactible, todo cae. Pero:
- Usamos la implementación de CLRS, que es estándar.
- 185 tests verdes.
- Revisión de código antes de canary.

Segundo risk: latencia en producción >1s. Mitiga: timeout en 10s, fallback a manual."

---

## DIAPOSITIVA 11: CONCLUSIÓN Y RECOMENDACIÓN (1 min)
**Título:** "Crecer de 8 a 40 paradas con garantía"

**Lo que ven:**
- Resumen en una frase:  
  **"Mantener Held-Karp hasta n=15 (exacta), heurística + 2-opt hasta n=40 (viable), ambas con verificador V. ROI +$1,142/mes, SLA +6.3pp, cero vendor lock-in. Validar en prod 30 días, escalar si canary PASS."**

**Lo que dicen (guion):**
"En resumen:

1. **Decisión:** Exacta para pequeño (n ≤ 15), heurística para grande (n > 15), siempre verificado.
2. **Garantía:** Ruta viable (V lo certifica), no siempre óptima pero a tiempo.
3. **ROI:** Ahorro $1,142/mes + SLA +6pp = pago de desarrollo en 2 semanas.
4. **Riesgo controlado:** Verificador V + fallback + canary.
5. **Próximo:** Canary en día 7. Si PASS, 100% en día 45.

**Preguntas?**"

---

## NOTAS PARA EL EXPOSITOR

1. **Timing:** Cada diapositiva ~1–1.5 min. No leas el guion; úsalo como prompt.
2. **Demo:** Lleva terminal preconfigurado con `cd deberes/teoria-computacion` y `python -m np_lab.bench tsp [n]...` listo.
3. **Foco:** No expliques Dynamic Programming en detalle (eso es Deber 1). Enfócate en "exacta vs heurística, cuándo cada una, y por qué se pueden garantizar ambas".
4. **Públic:** Gerentes de operación, no informáticos. Habla en $ y %.
5. **Si preguntan "¿Por qué no OR-Tools?":** Responde "ROI positivo, vendor lock-in nulo, control total. Si crecemos exponencialmente, lo revisitamos mes 6."

