# File name conventions 

The following conventions will help uniformity in our file naming.

### Component File Naming
***
We favour the Pascal naming convention. Files created should be named using the following format:

```
{file title}.{file type}.{file extension}
```

`file title` - Indicates what the file is about. Examples include `Employee`, `Permission`, `Role`, etc.

`file type` - Indicates the type of the file. These should be `component` A file should have only one type.

`file extension` - Denotes the extension of the file, eg, `js`, `jsx` etc.

For example, an ExampleFile controller would be broken down thus:

```
file title: UserProfile
file type: component
file extension: js
```

Giving us `UserProfile.component.js`.
***

### File Naming
***
We favour the `dot separated` + `kebab-case` convention. Files created should be named using the following format:

```
{file title}.{file subtype}.{file type}.{file extension}
```

`file title` - Indicates what the file is about. Examples include `permission-type`, `employee`, `permission`, `role`, etc.

`file subtype` - The subtype of the file. The file may be an interface of a repository. In this case, the subtype is `repository`. A file can have more than one subtype, but they must all be separated by the period [.].

`file type` - Indicates the type of the file. These could be `controller`, `dto` `service`, `repository`, `interface`, etc. A file should have only one type.

`file extension` - Denotes the extension of the file, eg, `js`, `ts`, `json`, etc.

For example, an ExampleFile controller would be broken down thus:

```
file title: example-file
file type: controller
file extension: ts
```

Giving us `example-file.controller.ts`.
NOTE that in the example above, there's no file subtype.

If a file has subtypes, all subtypes should be listed in their respective positions with the file type listed last just before the file extension. For example, an interface for ExampleFile service should be named with the following parts:

```
file title: example-file
file subtype: service
file type: interface
file extension: ts
```

Giving us `example-file.service.interface.ts`.
***

These file naming conventions Wiki is mainly abstracted from [File naming convention](https://github.com/andela/engineering-playbook/blob/master/5.%20Developing/Conventions/readme.md#file-naming)