**This content applies to v6 and is no longer being maintained. For v7 and later, see current documentation [here](https://angular.io/cli/generate#application) and [here](https://angular.io/guide/file-structure).**

# Multiple Projects

Angular CLI supports multiple applications within one workspace.

To create another app you can use the following command:
```sh
ng generate application my-other-app
```

The new application will be generated inside `projects/my-other-app`.

Now we can `serve`, `build` etc. both the apps by passing the project name with the commands:

```sh
ng serve my-other-app
```

You can also create libraries, which is detailed in [Create a library](stories-create-library).