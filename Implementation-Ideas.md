These are some ideas for additional functions for this extension.

## CodeLense
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#codelens-show-actionable-context-information-within-source-code)

Every component reference (`"providing"`) gets a CodeLense marker:

* "Preview": On click, a peek preview of the referenced component is displayed (if available in workspace).
* "Jump to": On click, the manifest.json file defining the component is opened (if available in workspace)

## Diagnostics
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#provide-diagnostics)

* Report _problem_ on missing `impl` file for a component.
  * Is it possible to identify impl file?

## Find references 
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#find-all-references-to-a-symbol)

* Find references - For a component providing an interface, find all references (_provides_, -> _providing_) to it in workspace.

## Code completion
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#show-code-completion-proposals)

* List service interface names, when you type `"providing"`value.

## Commands
[VS Code extension point](https://code.visualstudio.com/api/extension-guides/command)

* Action "Create implementation" for a component with missing _impl_.

## Custom views
[VS Code extension point](https://code.visualstudio.com/api/extension-guides/tree-view)


***
* Bundle list browser
  * Display name and maybe version
  * Navigate to bundle on (double)click
  * Filter bundles list
  * Group by
    * Source: workspace, remote instance, ...
    * Product name: mup.upps, sdi

## Unknown extension point
* Go to bundle: Input Field with suggest. Type "map-v" to get "map-view" suggested and jump to it.

## General
* Load manifest.json from remote source (demos.xyz.de, vm1114.xyz.de).
***

***
