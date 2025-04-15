* 디텍토리 생성(터미널 이용)
```bash
import pickle
import numpy as np
import sys
import matplotlib.pyplot as plt
import pandas as pd

from sklearn import metrics
from sklearn.model_selection import cross_val_predict
from sklearn.tree import DecisionTreeClassifier
from sklearn import tree

from six import StringIO
import pydotplus 
from IPython.display import Image

sys.path.append("..")
from utils import plot_confusion_matrix

random_state = 42
classnames = ['Triclinic', 'Monoclinic', 'Orthorombic', 'Tetragonal', 'Trigonal', 'Hexagonal', 'Cubic']
```

* 디텍토리에 utils 폴더 생성 후 matrix 호출하기(error)
```bash
ImportError                               Traceback (most recent call last)
Cell In[6], line 17
     14 from IPython.display import Image
     16 sys.path.append("..")
---> 17 from utils import plot_confusion_matrix
     19 random_state = 42
     20 classnames = ['Triclinic', 'Monoclinic', 'Orthorombic', 'Tetragonal', 'Trigonal', 'Hexagonal', 'Cubic']

ImportError: cannot import name 'plot_confusion_matrix' from 'utils' (C:\Users\khane\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.11_qbz5n2kfra8p0\LocalCache\local-packages\Python311\site-packages\utils\__init__.py)
```



