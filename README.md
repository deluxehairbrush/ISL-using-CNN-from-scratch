# ISL-using-CNN-from-scratch
A classifier for accurate ISL (Indian Sign Language) alphabet classification by making a CNN (Convolutional neural Network) from scratch in Pytorch.  

Dataset used: https://www.kaggle.com/datasets/atharvadumbre/indian-sign-language-islrtc-referred?select=original_images from kagglehub.  

Chief learning resource: https://machinelearningmastery.com/building-a-convolutional-neural-network-in-pytorch/  

Current accuracy of model: ~67%  

## Results at a glance  
Metric | Performance  
Top-1 accuracy | 67%  
Top-3 accuracy |	97%    
Number of classes |	36  

## Confusion Matrix Analysis
<img width="3240" height="2880" alt="confusion_matrix" src="https://github.com/user-attachments/assets/c4a090f9-73fc-4889-8e51-cf0ba024f15c" />  
This is a row-normalized confusion matrix.
Key observations:
-Strong classification performance for several classes, with per-class recall reaching 98–100%.

-Significant confusion between visually similar gestures, particularly 0 and O, 2 and 6, and H and M.

-The difference between top-1 and top-3 accuracy indicates that the correct class frequently appears among the model's highest-confidence predictions, despite not always being ranked first.  

## Limitations

-The model achieves 67% top-1 validation accuracy, indicating scope for improvement in fine-grained gesture discrimination.

-Performance varies considerably across classes.

-Visually similar hand configurations remain challenging to distinguish.

