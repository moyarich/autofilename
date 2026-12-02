# AutoFilename

File and folder path suggestions as you type in VS Code.

Stop switching to the Explorer to look up filenames. AutoFilename helps you complete relative paths, project aliases, and web-root paths directly in your editor, including in imports, JSON configuration, and ordinary quoted strings.

## Installation

AutoFilename requires VS Code 1.95 or later.

Open the Extensions view and search for **AutoFilename** by `moyarich`, or install a published VSIX from [GitHub Releases](https://github.com/moyarich/autofilename/releases) using **Extensions: Install from VSIX...** in the Command Palette.

## Getting started

1. Open a saved file in VS Code.
2. Start typing a path inside single quotes, double quotes, or backticks.
3. Type `./` or `../` to see matching files and folders.
4. Select a suggestion to insert the filename or continue into a folder.

For example, start typing:

```ts
import logo from "./assets/";
```

AutoFilename suggests files and folders inside the `assets` directory relative to your current file.

You can also request suggestions manually with **Trigger Suggest** (usually Ctrl+Space). Suggestions appear automatically after path separators; suggestions immediately after opening quotes are optional.

## Features

- Relative file and folder paths in any enabled language.
- TypeScript and JavaScript project aliases from `tsconfig.json` and `jsconfig.json`.
- Custom path mappings and configurable web-root paths.
- Quoted paths in JSON, JSONC, and other saved documents.
- Folder-first suggestions, automatic directory slashes, and continued completion.
- Configurable extension trimming for JavaScript and TypeScript module imports.
- Hidden-file controls and support for common VS Code `files.exclude` patterns.
- VS Code Desktop, Web, remote, and virtual workspaces with a compatible filesystem provider.

## Path examples

### Project aliases

If your project has aliases in its nearest `tsconfig.json` or `jsconfig.json`, AutoFilename can suggest their target files.

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "utils": ["src/utils/index.js"]
    }
  }
}
```

Typing `@/assets/` inside an import suggests files in `src/assets/`. Exact aliases such as `utils` are also recognized.

The extension reads the nearest project configuration and uses the first target for each alias. Custom mappings take precedence over project aliases.

### Custom mappings

Create your own path shortcuts in VS Code's `settings.json`:

```json
{
  "autofilename.mappings": {
    "@images": "public/images",
    "@components": "${workspaceFolder}/src/components"
  }
}
```

Typing `@images/` suggests files from `public/images/` in your workspace. Mappings affect suggestions only; configure your application or bundler separately if it needs to resolve these paths.

### Web-root paths

For projects that serve static files from `public/`, configure:

```json
{
  "autofilename.webRoot": "public"
}
```

With this directory structure:

```text
public/
  img/
    logo.png
  index.html
```

Typing `"/img/"` suggests `logo.png`. Without a configured web root, leading-slash paths do not resolve to the operating-system root.

### JSON and configuration files

Path completion also works outside import statements:

```json
{
  "schema": "./config/",
  "icon": "/img/"
}
```

Ordinary quoted paths keep their file extensions, even when extension trimming is enabled for module imports.

## Settings

Open VS Code Settings and search for **AutoFilename**, or edit `settings.json` directly. Settings apply without reloading the extension and can be configured per workspace folder.

| Setting (prefix: `autofilename.`) | Default                      | Description                                                               |
| --------------------------------- | ---------------------------- | ------------------------------------------------------------------------- |
| `enabled`                         | `true`                       | Enable path suggestions.                                                  |
| `languages.include`               | `["*"]`                      | Enable suggestions in these VS Code language IDs.                         |
| `languages.exclude`               | `[]`                         | Disable suggestions in these language IDs.                                |
| `files.include`                   | `["*"]`                      | Enable suggestions in editor documents matching these filename patterns.  |
| `files.exclude`                   | `[]`                         | Disable suggestions in editor documents matching these filename patterns. |
| `extensions.trim`                 | `["js", "jsx", "ts", "tsx"]` | Omit these extensions from JavaScript and TypeScript module specifiers.   |
| `mappings`                        | `{}`                         | Map typed prefixes to workspace-relative directories.                     |
| `webRoot`                         | `""`                         | Resolve leading-slash paths from this workspace directory.                |
| `suggestOnQuote`                  | `false`                      | Request suggestions immediately after typing a quote.                     |
| `showHiddenFiles`                 | `false`                      | Include dotfiles and hidden directories.                                  |
| `respectFilesExclude`             | `true`                       | Respect supported VS Code file exclusion patterns.                        |
| `foldersFirst`                    | `true`                       | Sort folders before files.                                                |
| `autoSlashAfterDirectory`         | `true`                       | Insert a trailing slash after selecting a folder.                         |
| `autoTriggerNextSuggestion`       | `true`                       | Continue suggesting after inserting a directory slash.                    |

The older `insertTrailingSlash` and `continueAfterFolder` settings are also present; prefer the corresponding `autoSlashAfterDirectory` and `autoTriggerNextSuggestion` settings above.

### Customize where suggestions appear

For example, enable AutoFilename only in JavaScript, TypeScript, and JSON documents:

```json
{
  "autofilename.languages.include": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact",
    "json",
    "jsonc"
  ],
  "autofilename.files.exclude": ["*.min.js", "*.lock"]
}
```

Exclusions take precedence over inclusions. Use `["*"]` to include every language, or an empty language inclusion array to disable suggestions for all languages. See the [VS Code language identifiers](https://code.visualstudio.com/docs/languages/identifiers) reference for valid IDs.

### Keep file extensions in imports

```json
{
  "autofilename.extensions.trim": []
}
```

## Troubleshooting

**No suggestions?** Check that the document is saved, your cursor is inside a quoted path, AutoFilename is enabled, and the current language and filename are not excluded. Try typing a path separator or manually triggering suggestions.

**Missing files or folders?** Check `autofilename.showHiddenFiles` and VS Code's `files.exclude` settings. To ignore supported Explorer exclusions in suggestions, set `autofilename.respectFilesExclude` to `false`.

**Aliases not working?** Open the containing project folder in VS Code and check the nearest `tsconfig.json` or `jsconfig.json`, including its alias target. For a custom mapping, check the configured workspace-relative path.

**Using VS Code Web or a remote workspace?** Suggestions depend on the workspace filesystem provider supporting directory reads. The extension does not need to recursively index your entire project.

## Feedback

Report bugs or request features on [GitHub Issues](https://github.com/moyarich/autofilename/issues).

## License

See [LICENSE](./LICENSE).
