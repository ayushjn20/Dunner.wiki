## Prerequisites
 - Docker Client and Docker Engine (>=18) [[Link](https://docs.docker.com/install/)]
 - Golang (>=1.11) (For source code installation) [[Link](https://golang.org/doc/install)]
 - Dep (>=0.5) (For source code installation) [[Link](https://golang.github.io/dep/docs/installation.html)]

***

## 1. Install by compiling the source code.

1. Do a `dep ensure` to download all the dependencies of Dunner.

2. You can choose either of the method to install:
    - Using `make`
        ```bash
        $ make
        $ make test
        $ sudo make install
        ```
    - Using go commands
        ```bash
        $ go test ./... && go install
        ```
3. Do a version check.
    ```bash
    $ Dunner version
    ```

***

## 2. Install using snap
<TODO>

## 3. Install using the released deb package (For Ubuntu/Debian amd64)

1. Visit the release page of Dunner and download the `Dunner_<version>.deb` file.
2. Run the following command to install the binary.
   
    ```bash
    $ sudo deb -i Dunner_<version>.deb
    ```
3. Do a version check.
    ```bash
    $ dunner version
    ```