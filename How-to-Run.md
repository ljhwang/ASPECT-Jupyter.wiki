# How to Run this Notebook

## Software Required

ASPECT_Jupyter_v0.0.ipynb was developed using the following:
* Python 3.5.3
* IPython 4.0.3
* Jupyter 5.0: http://jupyter.org/
* Jupyter widget extension
* matplotlib
* numpy
* tables
* ParaView (optional): https://www.paraview.org/
* docker (optional): https://www.docker.com/

The user will need to install ParaView to complete all exercises but it is not necessary to run the notebook.

This notebook maybe used without docker but it is left up to the user to modify the notebook instructions. 
## Pre-Start
Download the docker image:

    docker pull tjhei/aspect-jupyter

Open a terminal window (bash).

Check to see what containers are running:

    docker ps -a

You may want to start with a clean slate and remove any non running containers:

    docker stop container_id

    docker container prune

Create a directory for your model input files and copy the following input files into your model input directory e.g. my_directory/ModelInput:
* convection_box.prm

* convection_box2.prm

* tutorial.prm

## Starting the Notebook
Start Docker

Open terminal window (bash)

Start the extension:

    jupyter nbextension enable widgetsnbextension --py --sys-prefix

Navigate to directory where your model is located:

    cd my_directory/ModelInput

Run Timo’s container with Jupyter notebooks and map your current working directory as input: 

    docker run -it -v "$(pwd):/home/dealii/aspect/model_input:ro" -d -p 8888:8888 --name tmpnb-aspect-jupyter tjhei/aspect-jupyter start-notebook.sh --NotebookApp.token=' ' 

In a browser, type:

    http://localhost:8888/tree?

Upload this notebook and all image files into the Jupyter Notebook browser:
* ASPECT_Jupyter_vx.x.ipynb

* aspect_www_small.jpg

* modularity1.png

* modularity2.png

* TempFinal.jpg

* TempInit.jpg

Start ASPECT_Jupyter_vx.x.ipynb

