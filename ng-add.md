`ng add <package>` is a command that will apply schematics-based transforms to your project.

Some examples:

* `ng add @angular/material2/layouts/master-detail`
* `ng add nativescript`

The CLI will download the specified package (via npm name resolution) without adding it to your local `package.json` and execute the `ng-add` schematic, if found.