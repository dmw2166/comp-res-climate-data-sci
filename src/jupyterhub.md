# Course JupyterHub

We have a JupyterHub for the course, in which you should do all of your assignments and take your notes.
[JupyterHub](https://jupyter.org/hub) is a multi-user Jupyter environment designed for companies, classrooms and research labs.

## Logging in

Log in at <https://chopin.ldeo.columbia.edu:8441/jupyterhub/> with the username and password that were sent to you by email.

You should have received that email from Dr. Gus Correa, Systems Programmer and Administrator at LDEO (Prof. Westervelt's home institution within Columbia University).
The physical server is called "chopin" and lives at LDEO.

## Where to put your files

| Location | Quota | Use it for |
|----------|:-----:|------------|
| `/home/your_username` (your home directory) | 10 GB | Code and notebooks. Home directories are backed up. |
| `/data9/G5053/work/your_username` (your work directory) | 50 GB | Large datasets |

In both paths, replace `your_username` with your own username.
In the terminal, your home directory can also be written as `~`, so `cd ~` takes you there from anywhere, and `~/assignments` means the `assignments` folder inside your home directory.

## Logging out

Please remember to actively log out of the JupyterHub when you are done using it.
It is not enough to simply close the browser or close your laptop screen.

## Learning the interface

The {doc}`Intro to JupyterLab <lectures/environment/intro_to_jupyterlab>` chapter explains how to use JupyterLab once you are logged in.
