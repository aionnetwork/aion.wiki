## Code Style

New code should follow the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) as provided in the file [google-style.xml](https://github.com/aionnetwork/aion/blob/master/IdeEnv/google-style.xml). 

You can also use the Google program that reformats Java code form [google-java-format](https://github.com/google/google-java-format).

## License

New files must have a license as described on the [license page](https://github.com/aionnetwork/aion/wiki/Aion-License-Header).

## Pull Requests

Pull requests must be made to the `master-pre-merge` branch. 

Before you make a pull request please `rebase` your changes on that branch (or less preferable, use `merge` if rebase is difficult) and **make sure all the existing test pass**.

## Build system

Gradle is used for build scripts and dependency management.  

The root Gradle project is defined by the top-level `build.gradle` (in root of aion project directory) file.  Each Aion module (i.e. the directories beginning with 'mod', modFastVM in submodule [aion_fastvm](https://github.com/aionnetwork/aion_fastvm), and submodule [aion_api](https://github.com/aionnetwork/aion_api)) acts as a subproject.  aion_api is also set up in a way such that it can act as a subproject (if used within the aion project) or as a standalone root project.

The root `build.gradle` defines build logic used by all the subprojects.  Dependencies for modules (on other subprojects, files, or third-party libraries) should be defined within the subproject.