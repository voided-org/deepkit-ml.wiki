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

### Docker

#### `image`

Every experiments runs on Docker, so to tell Docker which base image should be used, you need to specify the `image` option. Here you can enter public available docker images or if your docker engine is authenticated with an private repository, you can also enter private image names.

#### `install`

In many cases a already existing Docker image is not enough. Your probably need some own versions of certain python packages or system libraries. You can either build your own Docker image, publish it, and then use it in the `image` option. Or you specify your installation commands in the `install` option. Here you can run arbitrary shell commands that are executed based on your `image` Docker image. The generated image is then used and cached.

It's good practice to not use latest tag. Instead specify an already existing tag, so you get reproducibility.

It's a good idea to install your python dependencies here so you don't install it all the time in a new experiment.

```
image: python:3.7
install:
 - pip install tensorflow keras
```

#### `install_files`

When you use `install` then per default in the build process are no files included of your actual experiment. You can change that by using `install_files`. Common use-cases is for example when you install python dependencies and you specified all dependencies already in your `requirements.txt`.

```
image: python:3.7
install:
    - pip install --upgrade pip
    - pip install -r requirements.txt
install_files:
    - requirements.txt
```