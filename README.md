### Guide Questions (Student Reflection & Explanation)
Students must answer the following:
https://colab.research.google.com/drive/14x8paxDEco5-OTP3g6tsj8u5CXJzc2NK?usp=sharing

1. Dataset Preparation
• How did you organize your dataset in Google Drive?

I made one main folder, then I created folders for each plant. Each folder has the name of the plant like Abies nordmanniana, Araucaria heterophylla, and others. Every folder has around 250 images.

• Why is folder structure important for TensorFlow image loading?

Folder structure is important because TensorFlow uses the folder name as the label. This helps the model know what plant each image is.

2. Model Training
• What is the role of convolutional layers in image classification?
Convolutional layers help the model see important parts of the image like shape, color, and pattern. This helps the model tell the difference between plants.

• Why do we split data into training and validation sets?
We split the data so the model can learn first (training) and then we test if it learned well (validation).

3. Performance Analysis

• What accuracy did your model achieve?
My model got around (put your accuracy here, like 90%).

<img width="1005" height="460" alt="image" src="https://github.com/user-attachments/assets/045fb27e-e0b8-4289-b20d-c1b3785435db" />


• How did the number of images affect the model’s performance?
Having 250 images per class helped the model learn better. More images means better accuracy.

4. Critical Thinking

• What challenges did you encounter while using your own dataset?
Some problems I experienced:

Some plants look the same
Some images are blurry
Different lighting and background

These made it harder for the model to learn.

• How can data augmentation improve your model?
Data augmentation adds more images by rotating, flipping, or zooming. This helps the model learn better and become more accurate.


5. Application

• Suggest a real-world application for your trained model.
This model can be used to identify plants using a camera or image.

• How can this system be integrated into a mobile or web application?
The model can be used in a mobile or web app where users upload a picture, and the app will show the plant name.










Visualization & Overfitting

1. What signs indicated overfitting in your first model?
The training accuracy was high, but validation accuracy was low. The model did not perform well on new data.

2. How did data augmentation affect validation accuracy?
It improved the validation accuracy because the model saw more varied images.

Model Improvement

3. What is the purpose of dropout layers?
Dropout removes some neurons during training to prevent overfitting.

4. Why does data augmentation improve generalization?
It adds more variety to the data, so the model can work better on new images.

Performance Comparison

5. Compare accuracy before and after improvements.
Before: lower validation accuracy
After: higher and more stable accuracy

6. Which technique contributed most to improvement?
Data augmentation helped the most.

Deployment & Application

7. Why is saving the model important?
So we can use the trained model again without training it again.

8. How can this model be deployed in a real-world system?
It can be added to a mobile or web app where users upload images and get results.
