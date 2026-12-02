# Locize download action

Download translation files from [Locize](https://locize.com).
It uses the Locize CLI behind the scene. For detailed documentation of the Locize CLI, please [visit the documentation](https://github.com/locize/locize-cli#download-current-published-files).

## Inputs

### `project-id`

The project-id that should be used. **Required** unless `LOCIZE_PROJECTID` (or `LOCIZE_PROJECT_ID`) is set in the environment.

### `path`

**Optional** Specify the path that should be used (default: locales).

### `version`

**Optional** The version that should be targeted (default: latest).

### `format`

**Optional** File format of namespaces (default: json; [nested, flat, xliff2, xliff21, xliff22, xliff12, xlf2, xlf21, xlf22, xlf12, android, yaml, yaml-rails, yaml-rails-ns, yaml-nested, yml, yml-rails, yml-nested, csv, xlsx, po, strings, resx, fluent, tmx, laravel, properties, xcstrings]).

### `language`

**Optional** The language that should be targeted.

### `namespace`

**Optional** The namespace that should be targeted.

### `cdn-type`

**Optional** Specify the cdn endpoint that should be used (`standard` or `pro`, default: `standard`).

### `skip-empty`

**Optional** Skips to download empty files (default: true).

### `language-folder-prefix`

**Optional** This will be added as a local folder name prefix in front of the language.

### `path-mask`

**Optional** This will define the folder and file structure; do not add a file extension (default: {{language}}/{{namespace}}). Quote a mask that starts with `{{` in the workflow file.

### `reference-language-path-mask`

**Optional** The path mask of the reference language when its files have no language code, used instead of path-mask for that language; do not add a file extension, e.g. values/{{namespace}} for Android or {{namespace}} for Java and .NET (default: the reference language uses path-mask). Quote a mask that starts with `{{` in the workflow file. Requires locize-cli >= 12.13 (installed automatically).

### `clean`

**Optional** Removes the language folders or files the path-mask wrote into path; dot entries stay. Refused when path is the working directory or a git repository root, unless path-mask starts with a folder (default: false).

### `unpublished`

**Optional** Downloads the current (unpublished) translations. Counts as private downloads: included from the Growth plan on, refused (403) on Free, Starter and Starter-Plus. Needs the api-key to be passed (default: false).

### `api-key`

**Optional** The api-key that should be used.


## Example usage

```yaml
uses: locize/download@v4
with:
  project-id: ${{ secrets.LOCIZE_PROJECT_ID }}
  cdn-type: standard # optional, default is 'standard'
```