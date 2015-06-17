* git clone https://github.com/timrdf/csv2rdf4lod.git

```
bash-3.2$ cd csv2rdf4lod && ls

LICENSE
README.md
bin
build
build.gradle
lib
src
```

* Install [Gradle](https://docs.gradle.org/current/userguide/installation.html)
* `gradle compileJava`

```
bash-3.2$ gradle compileJava
:compileJava
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

BUILD SUCCESSFUL

Total time: 5.542 secs
```

* `gradle jar`

```
bash-3.2$ gradle jar
:compileJava UP-TO-DATE
:processResources UP-TO-DATE
:classes UP-TO-DATE
:jar UP-TO-DATE

BUILD SUCCESSFUL

Total time: 2.45 secs
```

* Grab the jar:

```
bash-3.2$ ls -lt build/libs/csv2rdf4lod.jar 
-rw-r--r--+ 1 lebot  staff  358587 Jun 16 21:31 build/libs/csv2rdf4lod.jar
```