# Bag-Of-Word-PyQT-CBIR-system
This project an  content base image retrival system. The program is written in python2.7. 
For environment anaconda has been used.
To use program follow those steps: <br />
1) Dowload anaconda and anaconda-navigator
      With using navigator download following feautures  <br />
      A)Download opencv 2.4.11 <br />
        By default navigator does not have opencv 2.4.11 you may use  <br />
        `conda install -c menpo opencv` <br />
      B)Download pyQt5 <br />
      C)Download googlesearch <br />
      D)Download google_image_download <br />
      E)Download matplot lib <br />
2)Configure the macro definitions in begining of code the most important ones described below: <br />
    * SVM_TRAINED_FILE_LOCATION -> the location of bof file you must put exact path of the file in here for ubuntu;
   `cd desktop/testFolder` <br />
   ` pwd ` <br />
   copy result in SVM_TRAINED_FILE_LOCATION like  <br /> 
   * SVM_TRAINED_FILE_LOCATION="home/user/desktop/testFolder/bof.pkl"  <br />
   * SVM_TRAIN_PATH -> the location of train path the program trained by caltech 101 data set which can downloaded 
     in [this](http://www.vision.caltech.edu/Image_Datasets/Caltech101/) link. 
     To use SVM_TRAIN_PATH; <br />
      A) create a directory in your local repository which is named train. <br />
      B) Extract caltech101 rar file inside in this directory. <br />
      C) write path name in to SVM_TRAIN_PATH <br />
    for ubuntu; <br />
    first goto directory project exist. <br />
    `cd home/user/desktop/testFolder/`
     after that use following command. <br />
    `wget http://www.vision.caltech.edu/Image_Datasets/Caltech101/101_ObjectCategories.tar.gz` <br />
     With using wget you will dowload caltech data set into the current folder after that create a directory 
     which is called train and copy the content into it. <br />
    `mkdir train` <br />
    `tar xvzf 101_ObjectCategories.tar.gz -C train/` <br />
    `mv 101_ObjectCategories/* .` <br />
    `rm -rf 101_ObjectCategories/` <br />
    Get the name of train folder and write down in SVM_TRAIN_PATH for exp ; <br />
    SVM_TRAIN_PATH="home/user/desktop/testFolder/train"
        To activate code you need do uncomment  #trainDataSet() method by removing "#" sign. The program test 
    each 
    class and give you some logs on console screen after that it publish a histogram like above.<br />
    * GOOGLE_GIMAGE_OUTPUT_PATH -> This folder needen when a SVM prediction done. After prediction program 
    downloads images on this path temporarily for retrival process.
    * GOOGLE_GIMAGE_COUNT -> This is for to adjust how many image will be dowloaded according to svm 
    prediction<br />
    * GOOGLE_URL_COUNT -> This is for number of url which showed on gui to user from the svm prediction <br />

    * SVM_TEST_PATH -> to test path user need to follow same precedure as to "SVM_TRAIN_PATH". To test data set 
    we used caltecth101 data set and we devided sets into 3 part which has higher rate from seventy percent 
    lover than ten percent and avarage about forty procent.which are showed below:
    # Around below 10 percent succes rate: 
![testBelov10](https://user-images.githubusercontent.com/21033733/71323952-1c105100-24ea-11ea-88ea-937bae3b95ed.png)

# Around 40 percent succes rate:
![testAround40](https://user-images.githubusercontent.com/21033733/71323927-aefcbb80-24e9-11ea-9be3-107f395bee95.png)


# Above 70 percent:
![testAbov70](https://user-images.githubusercontent.com/21033733/71323943-eec3a300-24e9-11ea-91aa-8752eec3afd7.png)


 
