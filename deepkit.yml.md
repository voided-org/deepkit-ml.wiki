# Experiment definition



```
# deepkit.yml

# Optional label which is display in the app
label: Cifar10 Partial

# Docker image. Can be any image, even private.
image: tensorflow/tensorflow:latest-gpu

# Add those files to the docker build process. Equivalent to "ADD" in Dockerfile.
install_files:
    - requirements.txt
# Steps that will be executed only to build a new docker image based on `image`. This is cached. Equivalent to "RUN" in Dockerfile.
install:
    - pip install --upgrade pip
    - pip install -r requirements.txt
    - python -c 'from keras.datasets import cifar10; cifar10.load_data()'



# Optional: add ./saved_models/ to the experiment as output artifacts/files.
output: saved_models

# Optional: request or limit resources. Per default all resources are used.
resources:
    cpu: 4
    memory: 4

# Hyper parameters that can be read using Deepkit Python SDK https://github.com/deepkit/deepkit-python-sdk
parameters:
    lr: 0.8
    batch_size: 128
    epochs: 100
    train_samples: 60000
    test_samples: 10000

# The actual command that is executed.
command: ls -al && python model.py
```


## All options

TBD.