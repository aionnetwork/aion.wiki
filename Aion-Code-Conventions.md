<!-- 
## Code Style

New code should follow the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) as provided in the file [google-style.xml](https://github.com/aionnetwork/aion/blob/master/IdeEnv/google-style.xml). 

You can also use the Google program that reformats Java code form [google-java-format](https://github.com/google/google-java-format).

### Setting up the IntelliJ google-java-format plugin

1. Open the settings window `File -> Settings...` and navigate to the `Plugins` tab.
2. Click the `Browse repositories...` button at the bottom of the page.
3. Search for `google-java-format` and click the `Install` button then restart IntelliJ.
4. Open the plugin settings window `File -> Settings... -> Other Settings -> google-java-format Settings`. Select the AOSP code style and check the `Enable google-java-format` radio button.

The import order is not handled by this plugin. To fix the import order, download the [IntelliJ Java Google Style file](https://github.com/aionnetwork/aion/blob/master/IdeEnv/google-style.xml) and import it into `File -> Settings... -> Editor -> Code Style -> Java`.

### Setting up the pre-commit hook

In your local project open or edit the `.git/hooks/pre-commit`.
Replace its contents with the following code, while updating the jar reference `/path/to/google-java-format-*-all-deps.jar` with your local path to the formatting jar:

```bash
#!/bin/sh

# Iterate over java files whose commit is: add, copy, modify, rename.
java_commits="$(git diff --name-only --cached --diff-filter=ACMR | grep ".*java$")"
for file in $java_commits
do
    # If file was removed but still in commit list, ignore it.
    if [ -f $file ]
    then
        echo formatting $file
        java -jar /path/to/google-java-format-*-all-deps.jar --replace --aosp $file
    fi
done
```

## License

New files must have a license as described on the [license page](https://github.com/aionnetwork/aion/wiki/Aion-License-Header).
-->

## Pull Requests

Pull requests must be made to the `master-pre-merge` branch. 

Before you make a pull request please `rebase` your changes on that branch (or less preferable, use `merge` if rebase is difficult) and **make sure all the existing tests pass**.

## Build system

Gradle is used for build scripts and dependency management.  

The root Gradle project is defined by the top-level `build.gradle` (in root of aion project directory) file.  Each Aion module (i.e. the directories beginning with 'mod', modFastVM in submodule [aion_fastvm](https://github.com/aionnetwork/aion_fastvm), and submodule [aion_api](https://github.com/aionnetwork/aion_api)) acts as a subproject.  aion_api is also set up in a way such that it can act as a subproject (if used within the aion project) or as a standalone root project.

The root `build.gradle` defines build logic used by all the subprojects.  Dependencies for modules (on other subprojects, files, or third-party libraries) should be defined within the subproject.