# Documentation Generation

## Index

-   ``source``: Contains the main .rst (reStructuredText) files used to write the documentation.
-   ``tutorials``: Includes Python scripts that demonstrate how to use the API step by step.
-   ``examples``: Showcases example use cases and applications of the Fury app.
-   ``build``: Stores the final generated documentation after the build process.

## Doc generation steps:

### Installing requirements

```bash
$ pip install -U -r requirements/default.txt
$ pip install -U -r requirements/optional.txt
$ pip install -U -r requirements/doc.txt
```

### Generate all the Documentation

Go to the `docs` folder and run the following commands to generate it.

#### Under Linux and OSX

```bash
$ make -C . clean && make -C . html
```

To generate the documentation without running the examples:

```bash
$ make -C . clean && make -C . html-no-examples
```
#### Under Windows

```bash
$ make clean
$ make html
```

To generate the documentation without running the examples:

```bash
$ make clean
$ make html-no-examples
```
