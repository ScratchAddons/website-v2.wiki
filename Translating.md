This page is written to let you know things related to translating the Scratch Addons website.

## Hosting

All localization files are uploaded to https://github.com/ScratchAddons/website-i18n (later will be called **the i18n repository**), with translatable strings being uploaded to Transifex on https://www.transifex.com/scratch-addons/scratch-addons-website. All translations should be done on the given Transifex link. 

The localized strings will be uploaded to the i18n repository, which then triggers the build workflow on https://github.com/ScratchAddons/website-v2 (later will be called **the Hugo repository**). These updates will be done at 00:00 GMT, with an offset of hours depending on traffic.

## Resources

There are various resources that you can translate on Transifex. The current kind of resources that can be translated are listed below.

- Hugo i18n strings (`hugo-i18n`)
- HTML, content (`html-content`)¹
- HTML, front matter (`html-front`)
- Markdown (`markdown`)¹

¹ This kind is separated into multiple resources.  

For more information, read [i18n repository files](https://github.com/ScratchAddons/website-v2/wiki/i18n-repository-files).

### Threshold

The threshold of the resources are listed below. Reaching these thresholds warrants a update on the i18n repository.

- HTML and Markdown files: 100% translated
The whole resource must be translated before it is updated. If a resource is updated, it will wait until it is completely translated before it gets updated on the website. No deletions are happening here.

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

### General

1. Unlike the extension counterpart, the translation of the website is quite lenient and flexible, so there's no need to rush. Start, stop, and continue at any time.
2. Make sure to not miss any tags. I recommend you copy the tags, then translating it. This will ensure that it will be displayed correctly.
3. It is recommended to sort by priority and do it from the highest. Also, use the search feature.
4. Be comfortable with Markdown. Other than the Markdown resources, Markdown could be used in other parts/resources. Here are some resources that you can take a look.
   - [Markdown Guide](https://www.markdownguide.org/)
   - [Markdown Tutorial](https://www.markdowntutorial.com/)
   - [Mastering Markdown · GitHub Guides](https://guides.github.com/features/mastering-markdown/)
4. Any big changes will be announced through Transifex.

### Documentation

The Documentation is probably the largest section to translate on the whole website, yet only select people read it. So, if you are quite ambitious and think you have enough time and effort to translate Scratch Addons, you can go ahead and translate it. But, there are more things that you need to know before translating it.

1. Try to finish other resources before go ahead and translate it.
1. Familiarity with Markdown and the Scratch Addons extension is required, so be familiar with it.
2. Content may change at any time, with or without warning.
3. Remember, there is no need to rush! Start, stop, and continue at any time.