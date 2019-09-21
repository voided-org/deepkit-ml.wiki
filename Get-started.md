Alpha version

## Requirements

In order to execute experiments on your working machine you need to install Docker.

- Install Docker CE for macOS: https://hub.docker.com/editions/community/docker-ce-desktop-mac
- Install Docker CE for ubuntu: https://docs.docker.com/install/linux/docker-ce/ubuntu/

For GPU support on Linux, you need at least Docker version 19.03.1

## Download
To use Deepkit on your computer, you need to download it first. https://github.com/deepkit/deepkit/releases
Make sure to download the newest version.

## Start it

On macOS, move the downloaded Deepkit.app into your Applications folder. Then when you start for the first time a new version, you need to allow the execution of the app in System settings > Security & Privacy > General, press "Open anyway".

On Linux, you need to start the app using your terminal:

```
cd ~/Downloads
tar xf ./deepkit-*.tar.gz
./deepkit-*/Deepkit
```

## Install CLI tools

Once the app is opened for the first time, you get asked to install the CLI tools that come with the app. Press yes to install it to `/usr/local/bin/deepkit`. You can now use `deepkit` in your terminal.

## Create first project

### GUI

Once the app is opened, press on the top left "+" button, then "Project". Enter the project name and choose the location of your source code (where your training code lives).

### CLI

You can do the same using the CLI tools. Change the working directory in your terminal to your project directory and execute `deepkit init`. The project name is automatically the name of your current directory.

```
cd ~/myprojet/project-wonderful
deepkit init
```

### Create your first experiment definition

To execute an experiment, you need to tell Deepkit what your experiment is. This includes the command that needs to be executed, a Docker image name which will be used for that command, and optional (hyper)parameters, image instructions, etc.

Create in your project directory the file `deepkit.yml`.

```
# deepkit.yml
image: alpine
command: ls -al && echo Hello World
```

That's the most minimal experiment definition. Per default all your files in that directory will be added to your experiment. Use `ignore` to ignore certain files.
You can create several files `experiment-a.deepkit.yml` in your root project directory or in sub directories like `experiments/experiment-b.deepkit.yml`.

For more complex experiments that involve your own scripts, build process, parameters, resource assignments, GPU training etc., please see following article: [deepkit.yml / Experiment definition](https://github.com/deepkit/deepkit/wiki/deepkit.yml)

### Start the experiment

Once at least one `deepkit.yml` has been created in your project directory, you can start the experiment either using the app or CLI. In the app you should choose your project on the left side and the press then play button. You can choose to run it locally or on your cluster.

#### CLI
Run in locally

```
$ cd ~/myprojet/project-wonderful
$ ls -al
-rw-r--r--  1 marc  staff    592 Sep 20 12:50 deepkit.yml
$ deepkit run

# run it on your clusters. A free server is assigned automatically
$ deepkit run -c
```

#### Cluster

To execute an experiment on a cluster, you first have to create a cluster and nodes in it. You can read more about that topic in TBD.