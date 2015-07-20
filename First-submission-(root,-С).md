There are С++ scripts to train TMVA in folder **baseline_c**.

__NOTE__: this code heavily relies on ROOT - library, frequently used by scientists in high energy physics.

* convert.c - converts csv file to root file
* tmva.c - trains simple gradient boosting, predicts test sample and creates **baseline_c.csv** submission file

Steps:

1. Clone the repository

  ```git clone https://github.com/yandexdataschool/flavours-of-physics-start```

2. Follow to the instructions in the **tau_data/README.md**
3. go to folder **baseline_c**

  ```cd baseline_c```

4. Create training.root

  ```echo '.x convert.c("../tau_data/training")' | root -b -l```
  
5. Create test.root
  
  ```echo '.x convert.c("../tau_data/test")' | root -b -l```

6. Train and prepare submission file

  ```echo '.x tmva.c' | root -b -l```

7. Send **baseline_c.csv** to the kaggle platform.