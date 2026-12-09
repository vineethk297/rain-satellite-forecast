# Rain Amount Estimation from Satellite Images

Kaggle class competition for CAP6415 at Florida Atlantic University.
The goal is to predict the rain amount for a region from its GOES satellite image.
Scored with RMSE.

## Approach
- Extract features from each image: brightness statistics, cloud coverage, and texture
- Add features from the file name: tile position and time of day
- Train a LightGBM regression model
- Validate with cross-validation grouped by satellite scene

## How to run
1. Open `rain_model.ipynb` in Google Colab.
2. Put the image zip files in your Google Drive.
3. Click **Runtime → Run all**.
4. The notebook creates `submission.csv`.
