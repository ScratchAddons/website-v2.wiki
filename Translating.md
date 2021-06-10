This page is written to let you know things related to translating the Scratch Addons website.

## Hosting

All localization files are uploaded to https://github.com/ScratchAddons/website-i18n (later will be called **the i18n repository**), with translatable strings being uploaded to Transifex on https://www.transifex.com/scratch-addons/scratch-addons-website. All translations should be done on the given Transifex link. 

The localized strings will be uploaded to the i18n repository, which then triggers the build workflow on https://github.com/ScratchAddons/website-v2 (later will be called **the Hugo repository**). These updates will be done at 00:00 GMT, with an offset of hours depending on traffic.

## Resources

There are various resources that you can translate on Transifex. The current kind of resources that can be translated are listed below.

- Hugo i18n strings (`hugo-i18n`)
- HTML, content (`html-content`)¹
- HTML, front matter (`html-front`)
- Markdown (`markdown`)¹²

¹ This kind is separated into multiple resources.  
² This kind is now paused for now due to bugs with Transifex.

For more information, read [i18n repository files](https://github.com/ScratchAddons/website-v2/wiki/i18n-repository-files).

### Threshold

The threshold of the resources are listed below. Reaching these thresholds warrants a update on the i18n repository.

- HTML and Markdown files: 100% translated
The whole resource must be translated before it is updated. If a resource is updated to add more strings, it will wait until it is completely translated before it gets updated again. No deletions are happening here.

- Other files (YAML files, etc.): 0% translated
The whole resource will always be updated when it is changed on Transifex. If the strings haven't been translated, it will use the English one.

### Priority

The priority of these translations are listed below. Keep in mind that this is just a recommendation. You can do it in any order.

1. Hugo i18n strings → all except strings ended with `Page`, eq. `AddonsPage`
2. Hugo i18n strings → `IndexPage`  
   HTML, front matter - /
3. HTML, content - /welcome  
   HTML, content - /farewell  
   HTML, front matter - /welcome  
   HTML, front matter - /farewell
4. HTML, content → others  
   HTML, front matter → others  
   Hugo i18n strings → others
5. Markdown

## Notes and warnings

1. Unlike the extension counterpart, the translation of the website is quite lenient and flexible, so there's no need to rush.
2. Make sure to not miss any tags. I recommend you copy the tags, then translating it. This will ensure that it will be displayed correctly.
3. It is recommended to sort by priority and do it from the highest.
4. Any big changes will be announced through Transifex.