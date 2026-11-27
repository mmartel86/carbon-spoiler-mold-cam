# Spoiler de fibra de carbono: pieza, molde, CAM y plantilla · Carbon fiber spoiler: part, mold, CAM & trim fixture

[Español](#español) · [English](#english)

![Spoiler](images/01_spoiler.png)

## Español

Flujo completo de una pieza automotriz de fibra de carbono, del diseño a la fabricación, hecho en Fusion 360:

| Etapa | Resultado |
|---|---|
| 1. Superficie | Spoiler de cajuela de 1200 mm, loft por 5 secciones con barrido en planta y corona de tapa |
| 2. Pieza | Laminado de 2 mm (≈ 470 g), superficie A definida |
| 3. Molde hembra | Bloque de tooling board 1280 × 260 × 177 mm, ceja de 60 mm para bolsa de vacío |
| 4. CAM | Desbaste por bolsillo (fresa plana 12 mm, ≈ 54 min) + acabado paralelo (bola 6 mm, paso 0.4 mm, ≈ 278 min). **Total ≈ 5.5 h** |
| 5. Plantilla de recorte | Base + 7 costillas de placa 1/4" que copian la superficie A, listas para corte CNC (`dxf_plantilla/`) |
| 6. Costo | Precio unitario estimado por pieza (abajo) |

![Molde](images/02_molde.png)
![Plantilla](images/03_plantilla.png)

### Precio unitario estimado por pieza (ejemplo)
Estructura: costo directo + indirectos + utilidad. **Todas las tarifas son supuestos ilustrativos**, no cotizaciones.

| Concepto | Cálculo | MXN |
|---|---|---:|
| Molde amortizado | (tooling board 0.059 m³ × $45,000 + CNC 5.5 h × $600 + acabado 6 h × $120) ÷ 50 piezas | 134 |
| Tela de carbono 200 g/m² | ≈ 1.3 m² × 1.3 desperdicio × $700/m² | 1,190 |
| Resina epóxica | 0.25 kg × $500/kg | 125 |
| Consumibles de vacío | bolsa, peel ply, malla, sellador | 250 |
| Mano de obra (con FSR) | laminado, curado, recorte y acabado 4 h × $120/h | 480 |
| **Costo directo** | | **2,179** |
| Indirectos 15 % | | 327 |
| Utilidad 15 % | | 376 |
| **Precio unitario** | | **≈ 2,882** |

Sensibilidad: el molde pesa poco por pieza a partir de ~20 piezas; el costo lo dominan la tela y la mano de obra.

### Contenido
| Carpeta | Qué hay |
|---|---|
| `cad/` | STEP con superficie, pieza, molde y plantilla |
| `dxf_plantilla/` | Base y 7 costillas de la plantilla de recorte |
| `images/` | Vistas del modelo |

### Pendiente
- Simulación del toolpath y postprocesado a G-code.
- Versión del CAM en SolidCAM.

---

## English

End-to-end workflow for an automotive carbon fiber part, designed in Fusion 360:
surface modeling → 2 mm laminate part → female mold in tooling board → 3-axis CAM
(pocket roughing 12 mm flat + parallel finishing 6 mm ball, ≈ 5.5 h) → CNC-cut trim fixture
(base + 7 ribs) → unit cost estimate (≈ 2,900 MXN per part with illustrative rates).

**Autor / Author:** Marco Rodríguez · Ensenada, B.C., México
