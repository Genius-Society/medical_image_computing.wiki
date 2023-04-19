(1)	Please describe the process of k-means clustering. What is the difference between supervised and unsupervised methods? What are their advantages and disadvantages?

Basic steps of k-means algorithm:<br>
a)	Select k objects from the data as the initial cluster centres;<br>
b)	Calculate the distance of each cluster object to the cluster centre to divide;<br>
c)	Calculate each cluster centre again;<br>
d)	Calculate the standard measurement function. If the method reaches the maximum number of iterations, stop, otherwise, continue the operation.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233115171-01852440-e872-4e67-83a5-fd58b42ed7c5.png"/><br>
<b>Figure 5: Process of K-means clustering</b>
</div>

<div align=center><b>Table 1: Differences between supervised and unsupervised methods</b><br></div>

| ML technique | Supervised | Unsupervised |
| --- | --- | --- |
| Process | In a supervised learning model, input and output variables will be given; | In unsupervised learning model, only input data will be given; |
| Input Data | Algorithms are trained using labelled data; | Algorithms are used against data which is not labelled; |
| Algorithms Used | SVM, NN, Linear and logistics regression, random forest, and Classification trees; | Unsupervised algorithms can be divided into different categories: like Cluster algorithms, Kmeans, Hierarchical clustering, etc; |
| Computational Complexity | Supervised learning is a simpler method; | Unsupervised learning is computationally complex; |
| Use of Data | Supervised learning model uses training data to learn a link between the input and the outputs; | Unsupervised learning does not use output data; |
| Accuracy of Results | Highly accurate and trustworthy method; | Less accurate and trustworthy method; |
| Real Time Learning | Learning method takes place offline; | Learning method takes place in real time; |
| Number of Classes | Number of classes is known; | Number of classes is not known; |
| Main Drawback | Classifying big data can be a real challenge in Supervised Learning; | You cannot get precise information regarding data sorting, and the output as data used in unsupervised learning is labelled and not known. |

<div align=center><b>Table 2: Advantages and disadvantages of supervised and unsupervised methods</b><br></div>

| Method | Supervised | Unsupervised |
| --- | --- | --- |
| Advantages | Analyst has control over the classification; Processing is tied to specific areas of known identity; Errors can be detected and often rectified; | No extensive prior knowledge of the study area is required; Opportunity for human error is minimised; Unique classes are recognised as distinct units; |
| Disadvantages | Analyst imposes a structure on data, which may not match reality; Training classes are generally based on field identification and not on spectral properties hence spectral signatures are forced; Training data selected by the analyst may not be representative of conditions present throughout the image; Training data can be timeconsuming and costly; Unable to recognise and represent special or unique categories not represented in the training data; | Spectral classes are not necessarily information classes; Analyst has little control over classes; Spectral properties change over time hence detailed spectral knowledge of different features may be necessary. |

(2)	Import KMeans from the sklearn.cluster package.

```
from sklearn.cluster import KMeans
```

(3)	Please group the pixels in slice 16 using the function of KMeans(). Show the results with 4, 8, 20 clusters, respectively. To show the results, please replace the intensity value at each pixel with the intensity value of its corresponding cluster centres and display the resulting image use the function imshow(). This will give each cluster a unique colour. Please compare the results.

```
count = 1
X = im_z.reshape((-1, 1))

estimators = [
    ('kmeans_4', KMeans(n_clusters=4)), 
    ('kmeans_8', KMeans(n_clusters=8)), 
    ('kmeans_20', KMeans(n_clusters=20))
]

for name, est in estimators:   
    kmeans = est.fit(X)
    labels = kmeans.labels_
    choices = kmeans.cluster_centers_.squeeze()
    img = np.choose(labels, choices)
    img.shape = im_z.shape
    plt.figure(figsize=(15, 15))
    plt.subplot(1, 3, count), plt.imshow(img, plt.cm.Spectral)
    plt.title(name)  
    count += 1
    plt.show()
```

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233115333-a865dc0d-920e-4c76-aee5-0ad7ede5353b.png"/><br>
<b>Figure 6: Results of task 3(3)</b>
</div>

(4)	If you repeat the algorithm for several times, will the results change?

The results slightly change after the algorithm is repeated for several times:

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233115412-d54e39fc-fc69-41be-887c-dbc6d13c71e2.png"/><br>
<b>Figure 7: Results of task 3(4)</b>
</div>

(5)	If 4 clusters are to be generated, please plot the relationship between withincluster sums of point-to-centroid distances (kmeans.inertia) and number of iterations (kmeans.n_iter). The x-axis corresponds to the number of iterations and the y-axis corresponds to the within-cluster sums.

```
trytime = 500
x_list = []
y_list = []

for i in range(trytime):
    kmeans = KMeans(n_clusters=4).fit(im_z)
    x_list.append(kmeans.n_iter_)
    y_list.append(kmeans.inertia_)

ax = plt.gca()
ax.set_xlabel('Number of iterations')
ax.set_ylabel('Within-cluster sums')
ax.scatter(x_list, y_list, c='r', s=20, alpha=0.5)
plt.show()
```

<div align=center>
<img width="605" src="![f8](https://user-images.githubusercontent.com/20459298/233115505-6bb4f3dc-2c0e-465b-b424-b741196def4b.png)"/><br>
<b>Figure 8: Results of task 3(5)</b>
</div>