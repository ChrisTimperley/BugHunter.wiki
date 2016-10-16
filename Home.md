Welcome to the BugHunter wiki!

# Architectural Overview

* **Fix** is used to provide details about a particular bug fix, and to act as an interface when accessing the files, abstract syntax trees, and other artefacts associated with a fix.
* **Storage** acts an interface to fix artefacts, overseeing access to on-disk abstract syntax trees, source code,  and AST differences. Hides the details of where files reside from the user, allowing various optimisations. 