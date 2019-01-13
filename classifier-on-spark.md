# Getting Started

### Overview

This program can be used for both training and classifying perpose
This program also exposes a RESTFul web service to expose classification/prediction as a service.
Please refer below details based on how you are planning to use this program

1. Get hold of pre-built distribution[TBD] or you can build from source by running `mvn clean package`

2. Unzip the pre-built distribution and follow the below details

3. Understand the folder structure of release upon unzipping

* spark-classifier_\<version>
    * /lib  : contains all dependent jars
    * /conf : contains classifier.properties, please review this file before running the program 
    * /model: the default model path where both model is saved (after training) and read (during classification service)
    * /osdq-spark_<version>.jar : the main driver jar

> Currently it support Random Forest and Multilayer Perceptron classifiers. Please set the same under `conf/classifier.properties`

4. Based on your need of training or classification/prediction service 

    ####If you just want to use the classification/prediction service, please run below command.
    
    ```bash
    java -cp spark-classifier-<version>-SNAPSHOT.jar:lib/*:conf org.arrahtech.service.ClassifierService
    ```
    
    After this you may post the RESTFul API http://localhost:4567/classify/<algorithm_name>/<label_name>
    
    ,where \<algorithm_name> can be "randon_forest" or "multilevel_perceptron" and \<label_name> would be the 
    label column name (column for which model was trained) in your training dataset
    
    > Currently label_name shouldn't have hyphen '-' character  
    
    With input record as a Json
    
    ```json
    [{
        "F1":"F1VALUE",
        "F2":"F2VALUE",
        "F3":"F3VALUE",
        "F4":"F4VALUE"
    }]
    ```
    
    > Please note above json is an array, so you can have multiple records in single request. 
    
    E.g. Using curl it can be invoked as 
    
    ```bash
    curl -XPOST http://localhost:4567/classify/random_forest/LABEL1 -d '[{
        "F1":"F1VALUE",
        "F2":"F2VALUE",
        "F3":"F3VALUE",
        "F4":"F4VALUE"
    }]'
    ```

    > Response JSON
    ```json
    [{
        "classifiedLabel": "EA",
        "probability": "0.951814884316891"
    }]
    ```


    #### If you want to train the model, please use below command.

    ```bash
    java -cp spark-classifier-<version>-SNAPSHOT.jar:lib/*:conf org.arrahtech.classifier.ClassifierTrainer
    ```
    
    The input file name and output model location can be defined inside `conf/classifier.properties`
    
    By default above command would assume that `conf/classifier.properties` file is correctly setup.