These are some ideas for additional functions for this extension.

## CodeLense (DONE)
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#codelens-show-actionable-context-information-within-source-code)

* Service interface name lenses, opening list of links if multiple, otherwise direct link
  * CodeLense 1: "12 services": Link above "providing" line
  * CodeLense 2: "5 other references": Link above "providing" line
  * CodeLense 3: "12 other services": Link above "provides" line
  * CodeLense 4: "5 references": Link above "provides" line

## Find references (DONE)
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#find-all-references-to-a-symbol)

* For a service interface name (no matter if used in "providing" or "provides"), show all references to it. That means all "provides" and "providing" properties that use that interface name

## Code completion (DONE)
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#show-code-completion-proposals)

* List service interface names, when you type `"providing"`value.

## Commands
[VS Code extension point](https://code.visualstudio.com/api/extension-guides/command)

* Action "Create implementation" for a component with missing _impl_.

## Custom views (DOING)
[VS Code extension point](https://code.visualstudio.com/api/extension-guides/tree-view)

* Bundle list browser
  * Display name and maybe version
  * Navigate to bundle on (double)click
  * Filter bundles list
  * Group by
    * Source: workspace, remote instance, ...
    * Product name: mup.upps, sdi

## Unknown extension point (DONE)
* Go to bundle: Input Field with suggest. Type "map-v" to get "map-view" suggested and jump to it.

## Enable/disable manifest.json schema validation (DONE)

If you are stressed out by manifest.json schema support, you should be able to turn it off.

See [this Stack Overflow question](https://stackoverflow.com/questions/58446418/set-programmatically-jsonvalidation-for-dynamic-mapping) for an implementation idea.
 

## Diagnostics
[VS Code extension point](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#provide-diagnostics)

* Report _problem_ on missing `impl` file for a component.
  * Is it possible to identify impl file?



## General
* Load manifest.json from remote source (demos.xyz.de, vm1114.xyz.de).
