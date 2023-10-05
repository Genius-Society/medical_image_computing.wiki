## Welcome to the Medical Signal Segmentation and Classification (MSSC) wiki!

The project is dedicated to the segmentation and classification of medical imaging signals including boundary detection filters, Kmeans clustering algorithms, support vector machines (SVM) and other methods. The dataset uses MRI data of size 157 x 189 x 68.

此项目致力于处理医图像学信号的分割与分类任务，包含边界检测滤波器、Kmeans聚类算法、支持向量机(SVM)等方法。其中数据集使用的是 157 x 189 x 68 尺寸的MRI数据。

## Edge Filters

Edge provides critical information about the shape of the region of interest (ROI) and serves as an important step in many segmentation algorithms. In this task, we work on the data in the axial view at slice 16 for edge detection. 
 
### (1)	Please calculate the image gradients along x and y directions with the function cv2.Sobel(), and the gradient magnitude using Numpy.sqrt() function, and plot image gradients ("Gx", "Gy") as well as gradient magnitude ("Gmat") using imshow() function.

```
Gx = cv2.Sobel(im_z, cv2.CV_64F, 1, 0, ksize=3)
Gy = cv2.Sobel(im_z, cv2.CV_64F, 0, 1, ksize=3)
Gmat = np.sqrt(Gx**2.0 + Gy**2.0)

plt.subplot(1,3,1), plt.imshow(Gx, cmap = 'gray')
plt.title('Sobel X'), plt.xticks([]), plt.yticks([])
plt.subplot(1,3,2), plt.imshow(Gy, cmap = 'gray')
plt.title('Sobel Y'), plt.xticks([]), plt.yticks([])
plt.subplot(1,3,3), plt.imshow(Gmat, cmap = 'gray')
plt.title('Final'), plt.xticks([]), plt.yticks([])
plt.show()
```

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233114923-a88324fe-1800-45a5-a6d1-1ecc6b0da77d.png"/><br>
<b>Figure 2: Results of task 2(1)</b>
</div>

### (2)	Please define the Prewitt kernels in both x and y directions, and use the cv2.filter2D() function to complete prewitt edge filtering.

```
kernel_x = np.array([[1, 0, -1],[1, 0, -1],[1, 0, -1]])
kernel_y = np.array([[1, 1, 1],[0, 0, 0],[-1, -1, -1]])
Gx = cv2.filter2D(im_z, -1, kernel_x)
Gy = cv2.filter2D(im_z, -1, kernel_y)
Gmat = np.sqrt(Gx**2.0 + Gy**2.0)

plt.subplot(1,3,1), plt.imshow(Gx, cmap = 'gray')
plt.title('Prewitt X'), plt.xticks([]), plt.yticks([])
plt.subplot(1,3,2), plt.imshow(Gy, cmap = 'gray')
plt.title('Prewitt Y'), plt.xticks([]), plt.yticks([])
plt.subplot(1,3,3), plt.imshow(Gmat, cmap = 'gray')
plt.title('Final'), plt.xticks([]), plt.yticks([])
plt.show()
```

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233114758-3c608c2e-01fd-418a-a031-05ad6a8e4a93.png"/><br>
<b>Figure 3: Results of task 2(2)</b>
</div>

### (3)	Please conducting a Canny edge detection with the function of feature.canny() and plot the results using imshow() function. Please briefly explain Canny edge detection. What are the values and meaning of the double thresholds used in your canny edge detection? Please change the lower and upper thresholds to (2, 5) and (3, 15), respectively; How does the edge detection change?

```
ef1 = feature.canny(im_z, 1.0, 2, 5)
ef2 = feature.canny(im_z, 1.0, 3, 15)

plt.subplot(1,2,1), plt.imshow(ef1, cmap = 'gray')
plt.title('(2, 5)'), plt.xticks([]), plt.yticks([])
plt.subplot(1,2,2), plt.imshow(ef2, cmap = 'gray')
plt.title('(3, 15)'), plt.xticks([]), plt.yticks([])
plt.show()
```

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233114820-d2a3e181-dc89-4138-9518-4d9a36df8ac3.png"/><br>
<b>Figure 4: Results of task 2(3)</b>
</div>

### (4)	What is spatial frequency? Are edge filters low-pass filtering operation or high-pass filtering operation?

The spatial frequency is an independent variable to describe the characteristics of an image. It can decompose the spatial change of an image pixel value into a linear superposition of simple vibration functions with different amplitudes, spatial frequencies and phases. The composition and distribution of this spatial frequency component is called the spatial frequency spectrum. Edge filters belong to high-pass filtering operation.