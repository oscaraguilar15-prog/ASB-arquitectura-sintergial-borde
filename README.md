# Arquitectura Sintergial del Borde (ASB)

Implementación numérica y formulación analítica de la **Arquitectura Sintergial del Borde (ASB)**, un modelo efectivo de geometría espectral discreta basado en un operador de Dirac quiral $D_{\mathrm{win}}$ definido sobre un grafo bipartito expansor con torsión cíclica $\mathbb{Z}_3$ y aritmética modular prima $\mathbb{Z}_p$.

## Contenido del Repositorio

* `manuscrito_2.tex` — Código fuente completo en LaTeX del artículo, incluyendo las auditorías numéricas y el Apéndice A con los ocho pilares analíticos en el límite termodinámico ($N \to \infty$).
* `manuscrito_2.pdf` — Versión compilada lista para lectura y cita académica.
* `scripts/` — Simulaciones en Python para:
  1. Construcción del sustrato modular ($N_{\mathrm{tot}} = 1565, p = 1567$) y descomposición en valores singulares (SVD).
  2. Barrido variacional libre sobre $(N_0, D)$ y evaluación del funcional de viabilidad espectral $\mathcal{V}(N_0, D)$.
  3. Proyección de fluctuaciones internas en el espacio dual de Fourier $\mathbb{Z}_p$ (matrices de Yukawa, mezcla CKM/PMNS y mecanismo *see-saw* Tipo I).
  4. Integración de ecuaciones del Grupo de Renormalización (RGE) a un lazo y estabilización del vacío electrodébil.
  5. Auditoría dinámica mediante modelos matriciales aleatorios de Monte Carlo de Cadenas de Markov (MCMC, Metrópolis–Hastings).

## Resultados Principales

* **Selección Variacional Ab-Initio:** El funcional de viabilidad espectral selecciona de manera única la configuración $(N_0 = 3, D = 4)$, determinando $\alpha_{\mathrm{GUT}}^{-1} = 30.894$ y $\epsilon = 0.17991$.
* **Sector de Sabor y Neutrinos:** Reproduce el ángulo de Cabibbo ($|V_{us}| = 0.2055$) y un espectro de neutrinos con jerarquía normal ($\sum m_\nu = 0.0634\;\mathrm{eV}$), estabilizando el acoplamiento cuártico del bosón de Higgs en $\Lambda_B = 6.10 \times 10^{10}\;\mathrm{GeV}$.
* **Frontera del Régimen Efectivo y Límite $N \to \infty$:** Las simulaciones MCMC delimitan el alcance de la dinámica matricial pura, mientras que el Apéndice establece el tratamiento exacto mediante transformada de Stieltjes, transición BBP, funciones de Bessel modificadas, flujo FRG de Wetterich, expansión de Seeley–DeWitt, distancia de Connes, cancelación de anomalías y espacios de Krein.

## Requisitos y Compilación

### Ejecución de simulaciones (Python 3.10+)
```bash
pip install numpy scipy matplotlib
