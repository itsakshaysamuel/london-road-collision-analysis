# Road Collision Analysis and Severity Prediction

Exploring 2024 road collisions and modelling accident severity and hotspots.

## What it covers

- Collision patterns by hour, day, month and light conditions
- Hotspot maps with K-Means and DBSCAN
- SMOTE class balancing
- Random Forest, XGBoost, Decision Tree and KNN severity models

## Files

- `london_road_collision_analysis.ipynb`: the notebook, with its saved outputs
- `requirements.txt`: Python packages it uses

## Data

Road casualty statistics 2024 collision CSV files, read from Google Drive. Some cells use modified copies of the data (`...-modified.csv` and `..._with_heavy_misclassification_....csv`), so results from those cells do not describe the original data.

No dataset files are included in this repository.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook london_road_collision_analysis.ipynb
```

This notebook was written for Google Colab. To run it elsewhere, replace the Google Drive or upload cells and update the file paths.

## License

Released under the [Apache License 2.0](LICENSE). Datasets and other third-party material keep their own licenses.
