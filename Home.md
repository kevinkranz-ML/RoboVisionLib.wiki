![image](https://github.com/kevinkranz-ML/RoboVisionLib/assets/149202325/ec4c417f-c862-498a-9be4-3e5213adf753)

1. [What is RoboVisionLib?](#what-is-RoboVisionLib)
2. [What is the purpose of RoboVisionLib?](#what-is-the-purpose-of-RoboVisionLib)
3. [What are the underlying concepts?](#what-are-the-underlying-concepts)
4. [How does it achieve its goals?](#how-does-it-achieve-its-goals)

# What is RoboVisionLib?
RoboVisionLib is an approach to create image libraries for specific computer vision purposes depending on the business' needs considering the time & cost budgets.

# What is the purpose of RoboVisionLib?
Businesses have very specific needs and usually need a customized solution to get the best results. Computer vision projects (e.g. inventory counter) require an image library with which the model can be trained with. Because creating such a library of labeled images is time & cost expensive, the methods used will focus on prioritization and automation.

# What are the underlying concepts?
![image](https://github.com/kevinkranz-ML/RoboVisionLib/assets/149202325/947f4d5c-eadd-4f47-8c80-966754e2c158)

# How does it achieve its goals?
The foundation of the image library are self-shot videos which are cut into images to get a substantial amount of reference material for the model. The images will be labeled manually and only to some extent to save time. Afterwards data augmentation will be used, in order to increase the size of the data pool. Synthetic data will then create a balance between the objects within the data pool. The model will be trained with a combination of CNN, active learning and semi-supervised learning; this training cycle ensures that the images are labeled to a higher extent while not being mislabeled. The trained model can then be used with a Logitech camera for live detection of the objects and their respective amount. The result will be transferred into an .xlsb-file for further processing.