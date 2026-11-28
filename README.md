# Spoiler de fibra de carbono: pieza, molde y plantilla · Carbon fiber spoiler: part, mold & trim fixture

[Español](#español) · [English](#english)

![Spoiler](images/01_spoiler.png)

## Español

Flujo completo de una pieza automotriz de fibra de carbono, del diseño a la fabricación, hecho en Fusion 360:

| Etapa | Resultado |
|---|---|
| 1. Superficie | Spoiler de cajuela de 1200 mm, loft por 5 secciones con barrido en planta y corona de tapa |
| 2. Pieza | Laminado de 2 mm (≈ 470 g), superficie A definida |
| 3. Molde hembra | Bloque de tooling board 1280 × 260 × 177 mm, ceja de 60 mm para bolsa de vacío |
| 4. Estimación de maquinado | Ejercicio básico de CAM en Fusion 360 para estimar el tiempo de CNC del molde: desbaste por bolsillo (fresa plana 12 mm, ≈ 54 min) + acabado paralelo (bola 6 mm, paso 0.4 mm, ≈ 278 min). **Total ≈ 5.5 h** |
| 5. Plantilla de recorte | Base + 7 costillas de placa 1/4" que copian la superficie A, listas para corte CNC (`dxf_plantilla/`) |
| 6. Costo | Precio unitario estimado por pieza (abajo) |

![Molde](images/02_molde.png)
![Plantilla](images/03_plantilla.png)

### Precio unitario estimado por pieza
Calculado con la plantilla de [costeo-manufactura](https://github.com/mmartel86/costeo-manufactura) (fórmulas visibles, supuestos ilustrativos):

| Concepto | MXN |
|---|---:|
| Materiales (tela, resina, consumibles de vacío) | 1,558 |
| Mano de obra con FSR + herramienta menor | 366 |
| Molde amortizado en 50 piezas (tooling board + 5.5 h CNC) | 86 |
| **Costo directo** | **2,010** |
| Indirectos, financiamiento y utilidad | 701 |
| **Precio unitario (sin IVA)** | **≈ 2,711** |

### Contenido
| Carpeta | Qué hay |
|---|---|
| `cad/` | STEP con superficie, pieza, molde y plantilla |
| `dxf_plantilla/` | Base y 7 costillas de la plantilla de recorte |
| `images/` | Vistas del modelo |

### Pendiente
- Simulación del toolpath y postprocesado a G-code.
- Profundizar en CAM (simulación, postprocesado, SolidCAM).

---

## English

End-to-end workflow for an automotive carbon fiber part, designed in Fusion 360:
surface modeling → 2 mm laminate part → female mold in tooling board → basic Fusion 360 CAM to estimate mold machining time
(pocket roughing 12 mm flat + parallel finishing 6 mm ball, ≈ 5.5 h) → CNC-cut trim fixture
(base + 7 ribs) → unit cost estimate (≈ 2,711 MXN per part, illustrative rates).

**Autor / Author:** Marco Rodríguez · Ensenada, B.C., México
