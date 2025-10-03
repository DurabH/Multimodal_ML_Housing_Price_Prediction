Multimodal Housing Price Prediction (Images + Tabular Data)

#Objective
The objective of this task is to build a multimodal machine learning model that predicts housing prices by leveraging both:
- Structured/tabular data (e.g., number of bedrooms, bathrooms, square footage).
- Unstructured image data (photos of houses).

This approach aims to improve prediction accuracy by combining visual and numerical features.


Methodology / Approach
1. Dataset Loading & Preprocessing
   - Loaded housing dataset containing both images and tabular attributes.
   - Preprocessed tabular features (scaled numerical features).
   - Preprocessed images (resized to 128×128 and normalized).

2. Model Development
   - Built a CNN to extract image features.
   - Processed tabular data using Dense layers.
   - Combined both feature sets via concatenation.
   - Final output layer predicts the house price.

3. Training
   - Split dataset into training and testing sets.
   - Trained the multimodal model using Adam optimizer and MSE loss.
   - Used early stopping to prevent overfitting.

4. Evaluation
   - Performance was evaluated on test data using:
     - MAE (Mean Absolute Error)
     - RMSE (Root Mean Squared Error)


Key Results / Observations
- The multimodal approach outperformed models using only images or only tabular data.
- CNN features provided useful insights about house condition and style.
- Tabular features contributed strongly (e.g., number of bedrooms, bathrooms, sqft).
- Final evaluation metrics:
  - MAE: 225897.92
  - RMSE: 308193.04


Conclusion
This project demonstrates the effectiveness of multimodal machine learning for real-world regression problems. Combining visual + structured data significantly improves performance in predicting housing prices.