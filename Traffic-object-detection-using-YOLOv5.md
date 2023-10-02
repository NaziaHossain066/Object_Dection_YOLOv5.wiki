# Project Overview

In this thesis, DNN for real-time vehicle detection in the challenging context of Bangladesh were explored. Using YOLOv5, trained on the "DhakaAI" dataset via PyTorch in Google Colaboratory, diverse vehicle types were accurately classified. Roboflow was used organized the dataset, ensuring high-quality inputs, while real-time detection was achieved through an IP camera, enabling seamless wireless video streaming. This research signifies a crucial step towards intelligent traffic systems and the integration of autonomous vehicles in Bangladesh.

## Dataset 

The dataset is composed of vehicle images, where an image contains a vehicle of one or more of 21 different classes of vehicle. This makes the dataset useful for multiple vehicle detection and recognition. 
The considered vehicle classes are: 
1. ambulance
2. auto-rickshaw
3. bicycle
4. bus
5. car
6. garbage van
7. human hauler
8. minibus
9. minivan 
10. motorbike 
11. Pickup 
12. army vehicle 
13. police car 
14. rickshaw 
15. scooter 
16. Suv 
17. taxi 
18. three-wheelers (CNG) 
19. truck 
20. van 
21. wheelbarrow

Training Set and Test Set 1: https://doi.org/10.7910/DVN/POREXF

## Data Preprocessing

Exposure variation ranging from -.25 to.25, rotation ranging from -15 to 15 degrees, cropping, cutout and blurring

## Model
Network Architecture for YOLOv5
![](https://github.com/NaziaHossain066/Object_Dection_YOLOv5/blob/main/YOLOv5-1.png)

## Result
![](https://github.com/NaziaHossain066/Object_Dection_YOLOv5/blob/main/metrics%20map%200.5.PNG)
![](https://github.com/NaziaHossain066/Object_Dection_YOLOv5/blob/main/results.png)

![](https://github.com/NaziaHossain066/Object_Dection_YOLOv5/blob/main/val_batch0_pred.jpg)
