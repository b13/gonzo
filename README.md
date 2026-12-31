> [!IMPORTANT]
> Gonzo is no longer maintained. TYPO3 has been able to update the URLs of subpages and create redirects [since version 10.1](https://docs.typo3.org/c/typo3/cms-core/main/en-us/Changelog/10.1/Feature-89115-Auto-createRedirectsOnSlugChanges.html) with EXT:redirects installed. To exclude a page when generating the URLs of its subpages, use [Masi](https://github.com/b13/masi).

# Gonzo for TYPO3

Take control of your Page URLs in TYPO3 v9.


## Installation

Install it via TER (extension key "gonzo") or via composer: `composer req b13/gonzo`

Afterwards activate the extension via Extension Manager. You should see a new module in the TYPO3 Backend.


## What does it do

* Changing URLs allows to also change URLs that start with the same path when editing a page.
* A new backend module allows to mass-change URLs starting with a certain URL to a different URL (Dialog box needed).
* Changing URLs allows to add (temporary) redirects when the redirects extension is installed.
* A list of recently changed URLs also shows a good track record on what has happened recently.
* Allow to exclude a certain page when generating URLs for its subpages.

## ToDo

- Everything.
- Use local vue.js and vue components.

## Credits

Made with ❤ by [b13 GmbH](https://b13.com), Germany. 2019.

## License

GPLv2+, see LICENSE.txt
