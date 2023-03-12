In most cases, you don't need to do anything specific after adding a new string or resources. Members with write access may trigger [the Source Update workflow](https://github.com/ScratchAddons/website-i18n/actions/workflows/update-source.yml) manually so that the additions appear faster on Transifex, but the workflow will run automatically as scheduled.

However, there are additional instructions for some type of resources, written below.

## New pages

After waiting for the page entry to appear on Transifex, you should edit the metadata of it with the format below:

### HTML, content

- Name: `HTML, content - [path after the first /]`
- Tags: `html-content html content`

### Markdown

- Name: `Markdown - [path after the first /]`
- Tags: `markdown content front-matter docs`

## New kind of resource

When adding a resource that requires another entry on Transifex, you should follow the steps after adding said files on the Hugo repository.

1. Add the resource on [the `.tx` file](https://github.com/ScratchAddons/website-i18n/blob/master/.tx/config). You don't need to add the source file since it would still be compared to the one on the Hugo repository. It's better to use the [Transifex Go Client](https://developers.transifex.com/docs/cli) for this.
2. Wait for the next update (or trigger [Source Update](https://github.com/ScratchAddons/website-i18n/actions/workflows/update-source.yml) manually).
3. Edit the resource metadata on Transifex.
4. Document the additions in [Translating](Translating) and [i18n repository files](i18n-repository-files).

If you need help on this, please contact us by using the Issues tab or through Discord.