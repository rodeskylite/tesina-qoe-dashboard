# Tesina QoE - EDA & Dashboard de Mediciones Reales

Análisis exploratorio y dashboard interactivo de métricas de red monitoreadas con `monitor_red.py` durante el período **4 abr – 8 may 2026** (dos máquinas: PC Windows + VM Ubuntu 22.04).

Continuación de [`tesina-qoe-mvp`](https://github.com/rodeskylite/tesina-qoe-mvp) — aquí se trabaja con datos reales en lugar del dataset sintético.

---

## Contenido

```
data/
  mediciones_completo.csv       # Dataset original (825 mediciones, 20 variables)

notebooks/
  02_eda_qoe_mediciones.ipynb   # EDA completo + etiquetado QoE

outputs/
  mediciones_qoe_labeled.csv    # Dataset con columnas bad_count y qoe_label
  fig_qoe_dist.png
  fig_timeseries.png
  fig_boxplots.png
  fig_patrones_temporales.png
  fig_correlaciones.png
```

---

## Variables del dataset

| Variable | Descripción | Fuente |
|---|---|---|
| `download_mbps` | Velocidad de descarga | iPerf3 |
| `upload_mbps` | Velocidad de subida | iPerf3 |
| `latencia_avg_ms` | Latencia promedio | ping |
| `jitter_ms` | Jitter | ping |
| `packet_loss_pct` | Pérdida de paquetes | ping |
| `dns_ms` | Tiempo resolución DNS | nslookup |
| `http_latencia_ms` | Latencia HTTP | curl → Cloudflare |
| `hora_del_dia` | Franja horaria (madrugada/mañana/tarde/noche) | derivada |
| `dia_semana` | Día de la semana | derivada |
| `es_finde` | 1 si es fin de semana | derivada |

---

## Metodología QoE

Se construye un índice `bad_count` sumando cuántas métricas están en zona "mala" según los percentiles del propio dataset:

- Métricas de degradación (latencia, jitter, packet loss, DNS, HTTP): se penaliza si superan el **P75**
- Métricas de rendimiento (descarga, subida): se penaliza si caen bajo el **P25**

| bad_count | qoe_label |
|---|---|
| 0 | buena |
| 1–2 | regular |
| ≥ 3 | mala |

**Distribución resultante:** buena 33.8% · regular 51.2% · mala 15.0%

---

## Hallazgos principales

- **Jitter** es el predictor más correlacionado con QoE degradada (r = 0.54)
- **Descarga** es el predictor negativo más fuerte (r = −0.43)
- La **mañana** concentra la mejor QoE (48.8% buena, solo 1.5% mala)
- La **noche** tiene la peor QoE (26.2% mala)
- Spike de degradación el **10 abr**: latencia 6.09 ms, packet loss 3.12%
- Caída de descarga el **1 may**: promedio 48.4 Mbps (vs. media general 110.8 Mbps)

---

## Instalación

```bash
git clone https://github.com/rodeskylite/tesina-qoe-dashboard.git
cd tesina-qoe-dashboard
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

---

## Próximos pasos

- [ ] Modelado predictivo (Random Forest, XGBoost)
- [ ] Tratamiento de clases desbalanceadas (SMOTE / pesos)
- [ ] Incorporar datos del segundo equipo (VM Ubuntu)
- [ ] Análisis de series temporales (autocorrelación, estacionalidad horaria)

---

## Programa

MACI — Magíster en Ciencia de Datos para la Innovación  
Universidad de Concepción · 2026
