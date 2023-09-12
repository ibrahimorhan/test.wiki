# TeamCity Project Build Types

Welcome to the user documentation for the different build types in the TeamCity project. This guide provides details on how to use and understand each build type's configuration.

## Table of Contents

- [Train Build](#train-build)
- [Update Dataset](#update-dataset)
- [Create Deployment](#create-deployment)
- [Switch Deployment](#switch-deployment)
- [Update Deployment](#update-deployment)

## Train Build

The "Train Build" is designed for training machine learning models. Training for yolov8 models is integrated with MLflow. It has one build step and the following configuration:

- **Name:** Train Build
- **Environment Parameters:**
  - `env.MLFLOW_TRACKING_URI`: The MLflow tracking URI (default: file://).
  - `env.CUDA_VISIBLE_DEVICES`: The CUDA visible devices (default: 1).
- **Parameters:**
  - `batch-size`: The batch size used during training (default: 64).
  - `checkpoint`: The path to the checkpoint file (default: yolov8m.pt).
  - `imgsz`: The image size used during training (default: 640).
  - `experiment-name`: The name of the experiment (default: new-dataset).
  - `data-path`: The path to the data file (default: googletanks.yaml).
  - `run-name`: The name of the run (default: First_Run).
  - `epochs`: The number of training epochs (default: 100).
  - `yaml`: The YAML configuration file (default: yolov8m.yaml).

### Build Steps

1. **Train Step:**
   - Step Content: Runs the training script with given parameters
   - Arguments: `run --experiment-name %experiment-name% -e train . -P yaml=%yaml% -P checkpoint_path=%checkpoint% -P epochs=%epochs% -P imgsz=%imgsz% -P batch_size=%batch-size% -P project=%experiment-name% -P name=%run-name% -P data-path=%data-path%`

### Usage Instructions

To use the "Train Build," follow these steps:

1. Access the TeamCity project interface.
2. Navigate to the "Train Build" configuration.
3. Set the `env.MLFLOW_TRACKING_URI` to experiments folder under yolov8 repo
4. Customize the build parameters as needed, adjusting batch size, checkpoint, image size, and other relevant settings.
5. Initiate the build to start the training process.

After the training completed, one folder will be created under yolov8 repo with `experiment-name` which includes run folders and weights and training related files. Another folder is created under experiments with experiment id. Run folders are created under that folder and that contains artifacts, metrics and parameters.

Training can be tracked via MLflow interface. MLflow server can be run with the following command:
```
mlflow server --backend-store-uri [path/to/experiments]
```

## Update Dataset

The "Update Dataset" build is used to update the dataset used for machine learning and versioning the dataset via DVC and Git. This build also converts the the dataset to YOLO version. It has the following configuration:

- **Name:** Update Dataset
- **Parameters:**
  - `googletanks_yolo_dataset_path`: The path to the YOLO dataset
  - `googletanks_dataset_path`: The path to the dataset.

### Build Steps

1. **Update Dataset Step:**
   - Step Content: Run the update_dataset scrip which updates the dataset via using the labelling jobs or given job ids.
   - Arguments: `update_dataset.py %googletanks_dataset_path% --use_labelling_jobs`

2. **DVC Step:** 
   - Step Content: Execute DVC commands (commit, push) to manage data versioning.

3. **Git Step:** 
   - Step Content: Commit and push dataset changes to Git.

4. **Convert YOLO Step:** Convert dataset to YOLO version
   - Step Content: Run a script that creates a new dataset in YOLO format from COCO format.
   - Arguments: `coco_script.py --dataset-path %googletanks_dataset_path% --yolo-path %googletanks_yolo_dataset_path%`

5. **Copy Images Step:** Copy images to new dataset
   - Step Content: Copy the images from old dataset to new dataset
   - Arguments: `cp -R %googletanks_dataset_path%/images %googletanks_yolo_dataset_path%/images`

### Usage Instructions

1. Access the TeamCity project interface.
2. Navigate to the "Update Dataset" configuration.
3. Customize the parameters as needed.
4. Enable the build if it's disabled.
5. Initiate the build to update the dataset.

## Create Deployment

The "Create Deployment" build type is designed for deploying machine learning models and managing deployment-related tasks. This build automates various steps required to create and deploy a model. Below, you'll find details about its configuration and usage.


- **Name:** Create Deployment

### Environment Parameters

The following environment parameters are used to configure the "Create Deployment" build:

- `env.MLFLOW_TRACKING_URI`: The MLflow tracking URI.
- `env.TRITON_MODEL_REPO`: The path to the Triton model repository.
- `env.TRITON_URL`: The Triton server URL.
- `env.CUDA_VISIBLE_DEVICES`: The CUDA visible devices.

### Regular Parameters

The following regular parameters are used to configure the "Create Deployment" build:

- `imgsz`: The image size used for deployment (default: 640).
- `script-path1`: The path to the script directory.
- `trt-weights`: The path to Triton TensorRT weights.
- `model-name`: The name of the deployed model.
- `device`: The device used for deployment.
- `onnx-weights`: The path to ONNX weights.
- `pt-weights`: The path to PyTorch weights.

### Build Steps

This build type consists of the following steps:

1. **ONNX Export Step:**
   - Step Content: Export a model with ONNX format
   - Arguments: `run . -e export-onnx -P weights=%pt-weights% -P path=%script-path1% -P imgsz=%imgsz% -P device=%device%`

2. **TensorRT Export Step:**
   - Step Content: Export a model with TensorRT format from ONNX model
   - Arguments: `run . -e export-trt -P path=%script-path1% -P weights=%onnx-weights% -P imgsz=%imgsz%`

3. **Copy Model to Triton Server Step:**
   - Step Content: Copy the TensorRT model to Triton Server folder.
   - Arguments:`cli_op.py --model %trt-weights%`

4. **Run Triton Server Step:**
   - Script Content: Launches the Triton server in a Docker container.
   - Arguments: docker run --gpus '"device=1"' --rm -d -p [PORT] -p [PORT] -p [PORT] -v %env.TRITON_MODEL_REPO%:/models nvcr.io/nvidia/tritonserver:22.07-py3 tritonserver --model-repository=/models --log-verbose=1 --model-control-mode=explicit

5. **Publish Model Step:**
   - Script Content: Publish Triton-flavored models to MLflow for seamless integration.
   - Arguments: `server/deploy/mlflow-triton-plugin/scripts/publish_model_to_mlflow.py --model_name %model-name% --model_directory %env.TRITON_MODEL_REPO%onnx_test --flavor triton`

6. **Create Deployment Step:**
   - **Arguments:** `deployments create -t triton --flavor triton --name  %model-name% -m models:/%model-name%/1`

## Update Deployment

The "Update Deployment" build type is designed for managing and updating deployed machine learning models. It automates various steps required to update a deployed model. Below, you'll find details about its configuration and usage.

- **Name:** Update Deployment

### Environment Parameters

The following environment parameters are used to configure the "Update Deployment" build:

- `env.MLFLOW_TRACKING_URI`: The MLflow tracking URI.
- `env.TRITON_MODEL_REPO`: The path to the Triton model repository.
- `env.TRITON_URL`: The Triton server URL.
- `env.CUDA_VISIBLE_DEVICES`: The CUDA visible devices.

### Regular Parameters

The following regular parameters are used to configure the "Update Deployment" build:

- `weights`: The weights file for the update (default: best.pt).
- `imgsz`: The image size used for the update (default: 512).

### Build Steps

This build type consists of the following steps:

1. **ONNX Export Step:**
   - **Arguments:** `run . -e export-onnx -P weights=%weights% -P imgsz=%imgsz%`

2. **TensorRT Export Step:**
   - **Arguments:** `run . -e export-trt -P weights=best.onnx`

3. **Create Directories Step:**
   - **Script Content:** Creates directories required for the update.

4. **Copy Model Step:**
   - **Script Content:** Copies the model file for the update.

5. **Publish Model Step:**
   - **Arguments:** `server/deploy/mlflow-triton-plugin/scripts/publish_model_to_mlflow.py --model_name onnx_test --model_directory %env.TRITON_MODEL_REPO%onnx_test/ --flavor triton`

6. **Update Deployment Step:**
   - **Arguments:** `deployments update -t triton --flavor triton --name onnx_test -m models:/onnx_test/2 -C version=2`

## Usage Instructions

To use the "Update Deployment" build, follow these steps:

1. Access the TeamCity project interface.

2. Navigate to the "Update Deployment" configuration.

3. Customize the regular parameters as needed, including `weights` and `imgsz` based on your project's requirements.

4. Customize the environment parameters as needed, including `env.MLFLOW_TRACKING_URI`, `env.TRITON_MODEL_REPO`, `env.TRITON_URL`, and `env.CUDA_VISIBLE_DEVICES`.

5. Initiate the build to start the update process. This build will execute the configured steps to update the deployed model on the Triton server.
