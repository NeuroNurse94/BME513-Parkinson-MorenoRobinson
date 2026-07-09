# Dataset

Este proyecto utiliza el **Parkinson's Data Set** del UCI Machine Learning Repository,
donado por Max Little (Oxford University).

- **Enlace oficial:** https://archive.ics.uci.edu/dataset/174/parkinsons
- **Tamaño:** 195 grabaciones de voz sostenida, 32 pacientes (147 grabaciones de
  pacientes con Parkinson, 48 de sujetos sanos), 23 variables acústicas por muestra.
- **Cita:** Little, M. A. et al. (2009). *Suitability of dysphonia measurements for
  telemonitoring of Parkinson's disease*. IEEE Transactions on Biomedical Engineering,
  56(4), 1015-1022.

## Cómo obtenerlo

No es necesario descargar ningún archivo manualmente. El notebook en
[`../notebook/`](../notebook/) obtiene el dataset automáticamente al ejecutarse, mediante
la librería oficial `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo
parkinsons = fetch_ucirepo(id=174)
X = parkinsons.data.features
y = parkinsons.data.targets
```

Esta librería se instala junto con el resto de las dependencias
(ver [`../requirements.txt`](../requirements.txt)).

## Nota metodológica

La documentación oficial de UCI reporta 31 sujetos. Durante el desarrollo de este
proyecto se verificó empíricamente, a partir del identificador de paciente embebido en
la columna `name` del dataset, que en realidad son 32 sujetos únicos. Ver Sección 3.1
del informe (`../report/InformeFinal_Proyecto_IASALUD.pdf`) para el detalle completo de esta verificación.
