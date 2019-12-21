# Bag-Of-Word-PyQT-CBIR-system
This project an  content base image retrival system. The program is written in python2.7. 
For environment anaconda has been used.
To use program follow those steps:

1) Dowload anaconda and anaconda-navigator 

      A)Download opencv 2.4.11

      B)Download pyQt5

      C)Download googlesearch

      D)Download google_image_download

      E)Download matplot lib

2)Install visual studio code and pull the code.

3)Download bof.pkl file.

4)Configure the macro definitions in begining of code the most important ones described below:

  *SVM_TRAINED_FILE_LOCATION -> the location of bof file you must put exact path of the file in here for ubuntu;

   `cd desktop/testFolder`

   ` pwd `

   copy result in SVM_TRAINED_FILE_LOCATION like 
   SVM_TRAINED_FILE_LOCATION="home/user/desktop/testFolder/bof.pkl" 
  *SVM_TRAIN_PATH -> the location of train path the program trained by caltech 101 data set which can downloaded 
     in [this](http://www.vision.caltech.edu/Image_Datasets/Caltech101/) link. 
     To use SVM_TRAIN_PATH;
      A) create a directory in your local repository which is named train.
      B) Extract caltech101 rar file inside in this directory.
      C) write path name in to SVM_TRAIN_PATH
    for ubuntu;
    first get the folder which your project exist after that use following command.
    `wget http://www.vision.caltech.edu/Image_Datasets/Caltech101/101_ObjectCategories.tar.gz`
     With using wget you will dowload caltech data set into the current folder after that create a directory 
     which is called train and copy the content into it.

    `mkdir train`

    `tar xvzf 101_ObjectCategories.tar.gz -C train/`

    `mv 101_ObjectCategories/* .`

    `rm -rf 101_ObjectCategories/`


