# Getting started

This document describes the usage instructions of the current stable version of Dunner.

1. Install Dunner by following one of the methods present in the 
[Installation Guide](https://github.com/leopardslab/Dunner/wiki/Installation-Guide).

2. Create a YAML file `.dunner.yaml` in your project directory.
It could look like as follows, 
    ```yaml
    publish:
      - image: node
        commands:
          - ["node", "--version"]
      - image: node
        commands:
          - ["npm", "install"]
      - image: mvn
        commands:
          - ["mvn", "--version"]
      - image: mvn
        commands:
          - ["node", "--version"]
    ```
    Have a look at [__How to write a Dunner file?__](https://github.com/leopardslab/Dunner/wiki/User-Guide#) to know about more complex examples of creating tasks for Dunner.
    
    **NOTE**: If you have created a YAML file with a different name, pass a flag `-t` with filename as the argument.

3. Now you can run a task with Dunner as follows,
    ```bash
    $ Dunner do publish
    ```
**NOTE**: Your source code will be mounted to a directory called `/dunner` in the task containers and will be the working directory by default. If you want to change the working directory of the container, define it in the `dir` field of that corresponding step.

---


# How to write a Dunner file

## Step Fields Reference

|    Field   | Description                                                                                                                                                                       |
|:----------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   `name`   | Name of the step that is being run here. It can be any alphanumeric string that is used for identification purpose only.                                                          |
|   `image`  | Image name or repository digest that has to be pulled from a registry. It is same as the first argument passed to the `docker pull ` command while pulling an image.              |
| `commands` | List of commands that has to be run inside the container built from the mentioned image or repository.                                                                            |
|   `envs`   | List of environment variables and their corresponding values that has to be exported inside the container.                                                                        |
|    `dir`   | To define the default working directory of dunner container where the current directory will be mounted. If no value is passed, working directory is set as `/dunner` by default. |
|  `mounts`  | List of directories that are to be mounted on the container.                                                                                                                      |
|  `follow`  | Name of some other task that has to be executed as step for this task.                                                                                                            |
|   `args`   | List of arguments to be passed to the task mentioned in the 'follow' field, which otherwise are passed through the command-line interface.                                        |


## Multiple commands
Since each step of the task is being executed inside the a different container, it is possible to run multiple commands inside a single step if there is a case of dependency of subsequent commands.

**Example**:
```yaml
build:
  - name: Setup
    image: node:latest
    commands:
      - ["npm", "--version"]
      - ["npm", "install"]
```


## Mounting external directories
It should be noted that there are two permission levels on which a directory can be mounted, viz., _Read-Only_ and _Read-Write_. The syntax for a directory mount is `<src>:<dest>:<mode>`. Where `<src>` is the path of directory present on the host; `<dest>` is the _absolute_ path where the directory has to be mounted on the container; `<mode>` is either **`r`** or **`w`** for _Read-Only_ and _Read-Write_ permission level, respectively.

**Example**:
```yaml
build:
  - name: Hosting
    image: php:apache
    commands:
      - ["service", "apache2", "restart"]
    mounts:
      - ~/project/backend/src:/var/www:r
      - ~/project/media:/var/www/media:w
```


## Exporting environment variables
Environment variables need to be explicitly defined which are to be exported in the containers. Those can also be fetched from host environment variables, or values can be defined in the `.env` file. More in Advanced Usage section. 

**Example**:
```yaml
static:
  - name: handle_static
    image: python3
    commands:
      - ["django-admin", "collectstatic"]
    envs:
      - DJANGO_SETTINGS_MODULE=mysite.settings
```


## Passing arguments through cli
Sometimes, there are cases where some arguments are required to be chosen at time of commencing the task. It is a desirable feature to choose those arguments at the time of running the `do` command.

**Example**:
```yaml
build:
  - name: make
    image: java
    commands:
      - ["make", "-j$1"]
```
```bash
$ Dunner do build 8
```


## Use a task as a step for another task
There might be some incidents where a task is required to be run as a part of another task as some step. Dunner supports configuring the task file, i.e. the default `.dunner.yaml`, such that another task can be subsequently followed in a step of the original task.

**Example**:
```yaml
install:
  - follow: build
    args:
    - 8
build:
  - name: make
    image: java
    commands:
      - ["make", "-j$1"]
```
---


# Advanced Usage

## Dotenv file
<TODO>


## Asynchronous mode 
<TODO>


## Dry-run
<TODO>


## Verbose mode
<TODO>