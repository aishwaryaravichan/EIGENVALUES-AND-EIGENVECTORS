# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : Start the program and import the NumPy library.
### Step 2:Define the given matrix using numpy.array().
### Step 3:Find the eigenvalues and eigenvectors using numpy.linalg.eig().
### Step 4: Display the eigenvalues and eigenvectors, then stop the program.
 
## Program:
```
#Program to find the eigen values and eigen vectors.
#Developed by: AISHWARYA R
#RegisterNumber: 212225040013
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a= np.array([[2,2],[1,3]])
values,vectors=np.linalg.eig(a)
print('Eigen values are {} and Eigen Vectors are {} '.format(values,vectors))
```

## Output:
<img width="1346" height="237" alt="image" src="https://github.com/user-attachments/assets/24c90017-b295-4d2d-83dd-6a0008387fae" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
