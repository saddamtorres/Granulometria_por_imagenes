# Granulometría por imágenes con Python: ¿qué puede medir una foto?

Material del episodio especial del canal [Metalurgia + Data Science](http://www.youtube.com/@MetalurgiaDataScience).

**La idea:** una foto es como un juego de mallas. Tiene un tamaño mínimo que puede medir, y debajo de ese tamaño ningún modelo te salva.

## Qué hay aquí

| Archivo | Para quién |
|---|---|
| `Granulometria_por_imagenes.ipynb` | El notebook del video. No necesitas saber de machine learning ni tener GPU. |
| `Anexo_tecnico_ML.ipynb` | Los modelos, la validación y las comparaciones completas. |
| `datos/curvas_laboratorio.csv` | % que pasa por 11 mallas, 24 suelos. |
| `datos/granos_sam.csv` | Granos que detectó SAM en 127 fotos: diámetro y área. |
| `datos/embeddings_dinov2.npz` | Descripción numérica de cada foto con DINOv2 (solo la usa el anexo). |
| `datos/*_foto.jpg`, `datos/*_sam.jpg` | Fotos recortadas, sin y con los contornos de SAM. |

## Cómo correrlo

Abre cualquiera de los dos notebooks en Google Colab y ejecuta las celdas en orden. Los datos se descargan solos de este repositorio. El anexo descarga además las fotos originales de Zenodo (57.8 MB).

## Créditos y licencias

- **Fotos y curvas de laboratorio:** Soranzo, E. y D'Souza, A. (2025). *Close range images of soils and their particle size distributions*. Zenodo. https://doi.org/10.5281/zenodo.14725633. Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Cambios: las fotos se recortaron, se reescalaron a 4.6 pixeles por milímetro y a algunas se les dibujaron contornos; las curvas se interpolaron a 11 mallas.
- **Competencia:** Leibold, L. y Soranzo, E. (2026). *Predicting Soil Grain Size Distributions from Images*. Kaggle. https://www.kaggle.com/competitions/soil-grain-size-from-photos
- **Modelos:** Segment Anything y DINOv2, Meta AI (Apache 2.0).
