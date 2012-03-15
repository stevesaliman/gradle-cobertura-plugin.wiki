If you want to contribute on this project, then you need to be able to test your changes. If you have a build that currently uses Cobertura, it has a block that looks like this:

    buildscript {
        apply from: 'https://github.com/valkolovos/gradle_cobertura/raw/master/repo/gradle_cobertura/gradle_cobertura/1.0/coberturainit.gradle'
    }

In order to change your script to load from a local clone of the git repository, you need to change this to:

    buildscript {
        // I have no idea what goes here, but can't test until I do.
    }