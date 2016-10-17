Welcome to the BugHunter wiki!

Provides a small, but mighty high-performance interface for mining source code changes for C programs from version control repositories. Allows source code evolution tools to be easily built on top, without having the need to worry about bug identification, AST generation, differencing, and file storage.

Environmental variable `BUGHUNTER_ROOT` used to specify root directory used to contain artefacts, and to temporarily hold version-control repositories. 

# Internal Architecture

The source code of BugHunter is split across a small number of simple, well-defined classes, each residing within its own module.

* Each **Repository** instances provides access to the files and version control history for a particular source code project. Allows historical versions of files to be fetched without revealing its operations to the user.
* **Fix** is used to provide details about a particular bug fix, and to act as an interface when accessing the files, abstract syntax trees, and other artefacts associated with a fix.

  ```
  fx.difference("some_file.c") -> cgum.AnnotatedDifference
  fx.modified_files() -> ["some_file.c", "another_file.c"]
  fx.before() -> FixVersion
  fx.after() -> FixVersion
  ```
* **FixVersion** objects are designed to provide information about, and access to a particular version (i.e. fixed or faulty) of a given bug fix.

  ```
  fv.ast() -> cgum.RootNode
  fv.source() -> ????
  ``` 
* **Storage** acts an interface to fix artefacts, overseeing access to on-disk abstract syntax tree dumps, source code,  and AST difference files. Hides the details of where files reside from the user, allowing various optimisations.

* A single **Preprocessor** object is used to fetch, and if necessary, to generate the pre-processed form of a given source code file for a particular bug fix version. Behind the scenes, the object communicates with the Storage class to retrieve and save the pre-processed source code files.

  ```
  pp = Preprocessor(storage, threads=8)
  pp.preprocess(version) -> saved to storage
  ```

# Implementation Details

## Storage
The default **Storage** class, **ZippedStorage** stores its files in a zip archive, and uses SHA-1 to compact file paths. This storage class saves its contents to disk at `$BUGHUNTER_ROOT/storage`.

Disk space and file structure optimised for read-heavy usage.

## Preprocessing

To avoid any unintended side-effects, to protect the host (from potential security vulnerabilities in the compilation phase of a given project), and to ensure consistency between hosts, [Docker](https://www.docker.com/) is used to pre-process source code files, via the **DockerPreprocessor** class.

1. BugHunter invokes the `preprocess` executable within its `lib` directory, passing along the location of the repository on disk, together with the path to the Dockerfile that should be used when compiling.

   ```
   lib/preprocess /home/chris/bughunter/... [docker-file-location]
   ```
2. The invoked executable fires up a Docker instance using the specified image, if provided, or the base image if not. The image is constructed prior to the request, if necessary. Once the image has been constructed, a new container is generated for the request, and the (hidden) repository directory is mounted as a shared volume.

   ```
   docker --rm -v <BUGHUNTER_SRC>/docker:/bughunter \
               -v <REPOSITORY>:/repository \
               <DOCKER-IMAGE> \
               /bin/bash /bughunter/preprocessor.sh <USER_ID>
   ```

## Parsing & Differencing

To generate its abstract syntax trees and differences, BugHunter makes use of a Python interface to the well-known [GumTree](https://github.com/GumTreeDiff/gumtree) source code differencing tool, [pyCgum](https://github.com/ChrisTimperley/PythonCGum). The requirements of pyCgum, together with details of its interface can be found at its GitHub repository page.

To speed up successive analyses of a particular source code file, BugHunter optionally caches a JSON dump of its ASTs to disk. This option is enabled by default, in the interest of processing speed, but can be disabled to trade-off this performance for lower disk space utilisation.