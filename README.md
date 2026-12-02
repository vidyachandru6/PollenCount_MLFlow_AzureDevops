# PollenCount_MLFlow_AzureDevops
Pollen Count prediction using Gaussian models implemented as ML flow in Azure devops
The notebooks and data is organized as follows
Files:
Dataprep_classes: Contains classes for all data preparation required for this project namely
  First stage of dataprep: Merging of dataframes and getting one final csv each for training, validation and testing the model
  Premodel_dataprep: Extract the training features from the above csv files via pandas dataframes, normalization of the training input and output
  PostModel_dataprep: Model Predictions alongside the model input columns. In the case of training and validation, Model predictions of Pollen Count alongside actual pollen count
GPytorch_models: Contains classes for three Gpytorch models namely DeepGP, DSPP (Deep signma point processes based model) and Orthodecoupled model
  This notebook also contains training, validation and testing functions for each of the above 3 models
Model_TrainValidate:
   This notebook instantiates the dataprep classes and instantiates the model classes and runs the model through the 3 stages namely Train, Validate and Test
