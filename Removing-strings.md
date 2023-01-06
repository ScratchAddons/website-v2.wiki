**For parts of strings or resource**, you don't need to do anything specific after removing it. Members with write access may trigger [the Source Update workflow](https://github.com/ScratchAddons/website-i18n/actions/workflows/update-source.yml) manually so that the additions appear faster on Transifex, but the workflow will run automatically as scheduled.

However, **if you want to remove a whole file/resource**, you need to do the following instructions after the removal on the Hugo repository.

1. Remove the resource from [the `.tx` file](https://github.com/ScratchAddons/website-i18n/blob/master/.tx/config).
2. Remove the resource from Transifex.
3. Remove the files from [the i18n repository](https://github.com/ScratchAddons/website-i18n).
4. Remove the resource from [Translating](Translating) and [i18n repository files](i18n-repository-files).