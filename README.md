# Monitoring Vegetation Changes in Punjab Using NDVI and CNN

## Introduction
This is a demo project that shows how satellite images and AI can be used to study vegetation changes.  
We used NDVI (Normalized Difference Vegetation Index) from 2018 and 2022 to find areas of increase and decrease in vegetation.  
A pre-trained CNN model was used to make predictions on image patches. Heatmaps were created to show where big changes happened.

## Dataset
The project used the following files:
- **Punjab_NDVI_2018.tif** → NDVI raster for 2018  
- **Punjab_NDVI_2022.tif** → NDVI raster for 2022  
- **Punjab_NDVI_Diff_2018_2022.tif** → Difference raster (2022 minus 2018)  
- **Punjab_NDVI_CNN_Model.keras** → Pre-trained CNN model for vegetation prediction  

## Method
1. Load NDVI images using Rasterio.  
2. Clean missing values with NumPy.  
3. Compute NDVI difference: 2022 - 2018.  
4. Use CNN model on 64x64 patches to predict vegetation gain.  
5. Create heatmaps to visualize the results.  

## Results
- NDVI difference maps show where vegetation changed between 2018 and 2022.  
- CNN model gave local predictions on small patches.  
- Heatmaps highlight areas of high vegetation gain or loss.  

## Tools and Libraries
- Python   
- TensorFlow / Keras  
- Rasterio  
- NumPy  
- Folium / Heatmap  
- Matplotlib  

## Conclusion and Future Work
This demo project showed how NDVI and CNN can be used to detect vegetation changes in Punjab.  
In the future, this project can be made larger by:
- Using bigger datasets like Sentinel-2 and Landsat-8.  
- Handling big data with PySpark or Dask.  
- Training advanced AI models such as Vision Transformers.  
- Building an interactive dashboard (Streamlit, Plotly, Folium).  
- Adding prediction of future changes like deforestation or urban growth.  

This way, the demo can grow into a complete system for monitoring and predicting environmental changes.
