# Bag-Of-Word-PyQT-CBIR-system
This project an  content base image retrival system. The program is written in python2.7. 
For environment anaconda has been used.
To use program follow those steps:

1) Dowload anaconda and anaconda-navigator
      With using navigator download following feautures  <br />
      A)Download opencv 2.4.11 <br />
        By default navigator does not have opencv 2.4.11 you may use  <br />
        `conda install -c menpo opencv` <br />
      B)Download pyQt5 <br />
      C)Download googlesearch <br />
      D)Download google_image_download <br />
      E)Download matplot lib <br />
2)Install visual studio code and pull the code. <br />
3)Download bof.pkl file. <br />
4)Configure the macro definitions in begining of code the most important ones described below: <br />
  *SVM_TRAINED_FILE_LOCATION -> the location of bof file you must put exact path of the file in here for ubuntu;
   `cd desktop/testFolder` <br />
   ` pwd ` <br />
   copy result in SVM_TRAINED_FILE_LOCATION like  <br /> 
   SVM_TRAINED_FILE_LOCATION="home/user/desktop/testFolder/bof.pkl"  <br />
  *SVM_TRAIN_PATH -> the location of train path the program trained by caltech 101 data set which can downloaded 
     in [this](http://www.vision.caltech.edu/Image_Datasets/Caltech101/) link. 
     To use SVM_TRAIN_PATH; <br />
      A) create a directory in your local repository which is named train. <br />
      B) Extract caltech101 rar file inside in this directory. <br />
      C) write path name in to SVM_TRAIN_PATH <br />
    for ubuntu; <br />
    first get the folder which your project exist after that use following command. <br />
    `wget http://www.vision.caltech.edu/Image_Datasets/Caltech101/101_ObjectCategories.tar.gz` <br />
     With using wget you will dowload caltech data set into the current folder after that create a directory 
     which is called train and copy the content into it. <br />
    `mkdir train` <br />
    `tar xvzf 101_ObjectCategories.tar.gz -C train/` <br />
    `mv 101_ObjectCategories/* .` <br />
    `rm -rf 101_ObjectCategories/` <br />

