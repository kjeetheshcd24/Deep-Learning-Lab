# DLG LAB4 - Object Detection

## Aim
To detect objects in an image using two approaches: a one-stage detector (EfficientDet-D0) and a two-stage, R-CNN style detector (VGG16 + Selective Search).

## Programs
- **Program 1 - EfficientDet-D0** (`DLG LAB4 Program1 EfficientDet.ipynb`): pre-trained on COCO via TensorFlow Hub; draws labelled boxes for detections with confidence above 0.5.
- **Program 2 - VGG16 + Selective Search** (`DLG LAB4 Program2 RCNN.ipynb`): Selective Search proposes 200 regions, a pre-trained VGG16 (ImageNet) classifies each, and Non-Maximum Suppression (IoU 0.3) removes duplicate boxes.

Both notebooks run in Google Colab and ask you to upload an image.
