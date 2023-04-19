The MRI data, D, is stored as a 157-by-189-by-68 NumPy array. You can show image of each of the frame within the dataset using the imshow() function imported from matplotlib.pyplot. Please use this function to show the data in the axial view at slice 16, the data in the sagittal view at slice 64, and the data in the coronal view at slice 64. And set the aspect of the axis scaling (the ratio of y-unit to x-unit) to 0.5 when plotting the images.

```
import numpy as np
from skimage import io
from skimage import feature
import cv2
from scipy import ndimage
import matplotlib.pyplot as plt

D = io.imread("data/attention-mri.tif")
print(D.shape)

im_x = D[63,:,:]    #sagittal(x)
im_y = D[:,63,:]    #coronal(y)
im_z = D[:,:,15]    #transaxial(z)

plt.subplot(1,3,1), plt.imshow(im_x, cmap = 'gray', aspect = 0.5)
plt.title('Sagittal'), plt.xticks([]), plt.yticks([])
plt.subplot(1,3,2), plt.imshow(im_y, cmap = 'gray', aspect = 0.5)
plt.title('Coronal'), plt.xticks([]), plt.yticks([])
plt.subplot(1,3,3), plt.imshow(im_z, cmap = 'gray')
plt.title('Axial'), plt.xticks([]), plt.yticks([])
plt.show()
```

<div align=center>
<img width="605" src="![f1](https://user-images.githubusercontent.com/20459298/233115738-4e752119-f149-4a33-b5d9-d3363e5f139e.png)"/><br>
<b>Figure 1: Results of task 1</b>
</div>