This article provides an overview of what the various directories contain.

To simply take a look at the source code, you do not need to download it. You can look at the source directly with your web browser using [GitHub](https://github.com/IEDCMEC/techno-event-management).

In order to modify the source, you have to acquire it either by downloading a [snapshot](https://github.com/IEDCMEC/techno-event-management) of the sources

The repository is managed using [Turborepo](https://turbo.build/repo). Please refer to Turborepo docs for more advanced details about the folder structure.

## .husky
Contains configuration files for managing git hooks

## apps
Contains various standalone apps such as the web client, core server, etc.

## packages
Contains various reusable packages that are shared among the standalone apps in the apps folder. This may contain common eslint configurations, typescript configurations, etc.