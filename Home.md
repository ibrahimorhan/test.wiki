# TeamCity Project Build Types

Welcome to the user documentation for the different build types in the TeamCity project. This guide provides details on how to use and understand each build type's configuration.

## Table of Contents

- [Train Build](#train-build)
- [Update Dataset](#update-dataset)
- [Create Deployment](#create-deployment)
- [Switch Deployment](#switch-deployment)
- [Update Deployment](#update-deployment)

## Train Build

The "Train Build" is designed for training machine learning models. It has the following configuration:

- **Name:** Train Build
- **Parameters:**
  - `batch-size`: The batch size used during training (default: 64).
  - `checkpoint`: The path to the checkpoint file (default: yolov8m.pt).
  - `imgsz`: The image size used during training (default: 640).
  - `experiment-name`: The name of the experiment (default: new-dataset).
  - `data-path`: The path to the data file (default: googletanks.yaml).
  - `env.MLFLOW_TRACKING_URI`: The MLflow tracking URI (default: file:///home/lindedigital/projects/yolov8/experiments/).
  - `run-name`: The name of the run (default: First_Run).
  - `epochs`: The number of training epochs (default: 100).
  - `yaml`: The YAML configuration file (default: yolov8m.yaml).
  - `env.CUDA_VISIBLE_DEVICES`: The CUDA visible devices (default: 1).

### Build Steps

1. **Train Step:** Train the model with the following settings:
   - Working Directory: `/home/lindedigital/projects/yolov8/`
   - Executable Path: `/home/lindedigital/.pyenv/versions/yolov8/bin/mlflow`
   - Arguments: `run --experiment-name %experiment-name% -e train . -P yaml=%yaml% -P checkpoint_path=%checkpoint% -P epochs=%epochs% -P imgsz=%imgsz% -P batch_size=%batch-size% -P project=%experiment-name% -P name=%run-name% -P data-path=%data-path%`

### Usage Instructions

To use the "Train Build," follow these steps:

1. Access the TeamCity project interface.
2. Navigate to the "Train Build" configuration.
3. Customize the build parameters as needed, adjusting batch size, checkpoint, image size, and other relevant settings.
4. Initiate the build to start the training process.

Please note that specific values for parameters can be customized to meet your project's requirements.

## Update Dataset

The "Update Dataset" build is used to update the dataset used for machine learning. It has the following configuration:

- **Name:** Update Dataset
- **Parameters:**
  - `googletanks_yolo_dataset_path`: The path to the YOLO dataset (default: /home/lindedigital/projects/googletanks_v4_yolo).
  - `googletanks_dataset_path`: The path to the dataset (default: /home/lindedigital/data/googletanks_v4).

### Build Steps

1. **Update Dataset Step:** Update the dataset with the following settings:
   - Enabled: True
   - Working Directory: `/home/lindedigital/projects/tankfinder-backend/tankfinder/dataset/`
   - Executable Path: `/home/lindedigital/.pyenv/versions/yolov8/bin/python`
   - Arguments: `update_dataset.py %googletanks_dataset_path% --use_labelling_jobs`

2. **DVC Step:** Execute DVC commands to manage data versioning.

3. **Git Step:** Commit and push dataset changes to Git.

### Usage Instructions

1. Access the TeamCity project interface.
2. Navigate to the "Update Dataset" configuration.
3. Customize the parameters as needed.
4. Enable the build if it's disabled.
5. Initiate the build to update the dataset.

(Repeat similar sections for "Create Deployment," "Switch Deployment," and "Update Deployment" builds with their respective configurations, build steps, and usage instructions.)

Thank you for using the TeamCity project, and we hope this documentation helps you make the most of it!
