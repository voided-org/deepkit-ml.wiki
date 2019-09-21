# Experiment definition


Example:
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

#### `binds`

If you run your experiment on a server and that server has big datasets mounted, you probably want to make them accessible in your experiments per default. You can do so using the `binds` option. It has the same structure as you know from Docker cli `-v`.

```
image: python:3.7
binds:
   - "/path/on/server:/path/in/experiment"
```


### Experiment

#### `command`

Beside `image` the `command` option is one of most important ones. You enter here the actual command that is executed for each experiment. You can enter regular shell commands. Most of the time you want to execute here you own script, like a python script or a pre-build (in `install`) binary.

```
image: python:3.7
command: python script.py
```


#### `parameters`

The `parameters` allows you to set a map of key-value pairs that you can read in your script or in the `command` section. You can overwrite those easily in the app or in the CLI.


Use interpolation:
```
image: python:3.7
parameters:
    lr: 0.5
command: python script.py --lr={{lr}}
```

Use the Python SDK:
```
image: python:3.7
parameters:
    lr: 0.5
    batchsize: 32
    optimizer: adam
command: python script.py
```

```python
import deepkit

print(deepkit.floatparam('lr'))
print(deepkit.intparam('batchsize'))
print(deepkit.param('optimizer'))
```

Overwrite in the CLI:

```
$ deepkit run -p lr=0.3 -p batchsize=64
```


#### `ignore`

Per default all files are attached to experiment when you run `deepkit run` from your current working directory.
Sometimes you don't want to add build data, temp files, or foreign data sets. To exclude files from an experiment you should use the `ignore` option.


```
ignore: 
   - dist/
   - **/*.zip
command: python model.py
```


#### `output`

Beside analytical outputs that are sent using the Deepkit Python SDK, you can also add artifacts/output files at the end of your experiment. Those output files can be anything: images, weights, zips. Per default nothing is added to the experiment once started.

```
image: python:3.7
output:
   - saved_weights/
command: python model.py
```


#### `resources`

Resources come into play when you execute the experiment on the cluster. The cluster finds a server/node that can satisfy your resources definition and executes the experiment on it.

You can limit or request minimum resources of CPU, Memory and GPUs. Per default the whole machine is reserved (except GPUs, which need to be requested explicitly)


Request exactly 5 CPU cores, 5GB memory and 1 GPU core:
```
resources:
    cpu: 5
    memory: 5
    gpu: 1
```


Request at least 4 CPU cores, 4 GB memory and at least 2 GPU cores. The rest of server resources are automatically assigned, so that basically reserves the whole machine:
```
resources:
    minCpu: 4
    minMemory: 4
    minGpu: 2
```


Request at min 4 up to 12 CPU cores, min 5 and max 10 GB memory and one GPU with at least 5GB ram.
```
resources:
    minCpu: 4
    maxCpu: 12
    minMemory: 5
    maxMemory: 12
    gpu: 1
    minGpuMemory: 5
```

You can specify all resources also in the CLI:

```
$ deepkit run --minCpu 4 --gpu 1
```

