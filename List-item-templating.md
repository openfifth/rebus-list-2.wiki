In RL2 it is possible for users to define the HTML templates for the various material types. This is done with the "Global Settings" page of the Admin menu.

The schema we're using to store our data in (CSL schema) defines a large number of material "types", each type has its own template. It is therefore possible to have, say, books display in a different way to journal articles.

Each template is simple HTML with special tags for each material metadata field (such as title, author, ISBN etc.). A very simple book template might look like this:

```html
<h1><csl-title></csl-title></h1>
<h2><csl-author></csl-author></h2>
```

This template would display just the title and author for each material marked as a book in the list. A full list of all material metadata tags is at the bottom of this page.

It is possible to use any HTML elements and attributes in the template. This, in conjunction with the user defined CSS, which is also defined in the Global Settings page, offers a lot of control of list item display.

In addition to the main material metadata tags, there are a few special attributes that can be added to elements to control their display:

### hide-if-empty

When this is added to an element, the element will be hidden if any of its children metadata elements are empty. So, for example:

```html
<h1 hide-if-empty>Title: <csl-title></csl-title></h1>
```

This would cause the entire `<h1>` element to be not displayed if the title of the item is not populated.

```html
<div hide-if-empty>
   Title: <csl-title></csl-title>
   Author: <csl-author></csl-author>
</div>
```

This would cause the entire `<div>` element and its children to be not display if either the title or author of the item are not populated

### rebus-linkify

When this is added to an element, the element will be converted into a link to the catalogue record for the item. This will only happen if appropriate, i.e. the item has a catalogue ID and we have an OPAC URL defined in the config file. For example:

```html
<h1><csl-title rebus-linkify></csl-title></h1>
```

Would cause the title of the item to be linked to the catalogue record.

### \<rebus-collapse\>

This creates a collapsible section that can be expanded or collapsed, it useful for initially hiding data that can be expanded by the user. It accepts a number of attributes:

```html
<rebus-collapse expand-text="Expand" collapse-text="Collapse" element-class="panel panel-default" heading-class="panel-heading" body-class="panel-body">
   <csl-author></csl-author>
</rebus-collapse>
```

This causes the item author to be initially hidden within a collapsible box. The various attributes are:
* **expand-text** - The text that is displayed when the box is in its collapsed state.
* **collapse-text** - The text that is displayed when the box is in its expanded state.
* **element-class** - One or more CSS classes that should be applied to the entire box
* **heading-class** - One or more CSS classes that should be applied to the box heading
* **body-class** - One or more CSS classes that should be applied to the box body

### \<rebus-citeproc\>

This element generates a citation in the CSL format defined in the "CSL citation style" section of the Global Settings.

```html
<rebus-citeproc></rebus-citeproc>
```

Generates a citation at the position in the template where the \<rebus-citeproc\> element is placed.

### CSL tags

This is a list of all the CSL tags available for templates:

*  `<csl-abstract></csl-abstract>`  
*  `<csl-accessed></csl-accessed>`  
*  `<csl-annote></csl-annote>`  
*  `<csl-archive></csl-archive>`  
*  `<csl-archive_location></csl-archive_location>`  
*  `<csl-archive-place></csl-archive-place>`  
*  `<csl-author></csl-author>`  
*  `<csl-authority></csl-authority>`  
*  `<csl-call-number></csl-call-number>`  
*  `<csl-chapter-number></csl-chapter-number>`  
*  `<csl-citation-label></csl-citation-label>`  
*  `<csl-citation-number></csl-citation-number>`  
*  `<csl-collection-editor></csl-collection-editor>`  
*  `<csl-collection-number></csl-collection-number>`  
*  `<csl-collection-title></csl-collection-title>`  
*  `<csl-composer></csl-composer>`  
*  `<csl-container></csl-container>`  
*  `<csl-container-author></csl-container-author>`  
*  `<csl-container-title></csl-container-title>`  
*  `<csl-container-title-short></csl-container-title-short>`  
*  `<csl-dimensions></csl-dimensions>`  
*  `<csl-director></csl-director>`  
*  `<csl-doi></csl-doi>`  
*  `<csl-editor></csl-editor>`  
*  `<csl-editorial-director></csl-editorial-director>`  
*  `<csl-edition></csl-edition>`  
*  `<csl-event></csl-event>`  
*  `<csl-event-date></csl-event-date>`  
*  `<csl-event-place></csl-event-place>`  
*  `<csl-first-reference-note-number></csl-first-reference-note-number>`  
*  `<csl-genre></csl-genre>`  
*  `<csl-id></csl-id>`  
*  `<csl-illustrator></csl-illustrator>`  
*  `<csl-interviwer></csl-interviwer>`  
*  `<csl-isbn></csl-isbn>`  
*  `<csl-issn></csl-issn>`  
*  `<csl-issue></csl-issue>`  
*  `<csl-issued></csl-issued>`  
*  `<csl-jurisdiction></csl-jurisdiction>`  
*  `<csl-keyword></csl-keyword>`  
*  `<csl-language></csl-language>`  
*  `<csl-locator></csl-locator>`  
*  `<csl-medium></csl-medium>`  
*  `<csl-note></csl-note>`  
*  `<csl-number></csl-number>`  
*  `<csl-number-of-pages></csl-number-of-pages>`  
*  `<csl-number-of-volumes></csl-number-of-volumes>`  
*  `<csl-original-author></csl-original-author>`  
*  `<csl-original-date></csl-original-date>`  
*  `<csl-original-publisher></csl-original-publisher>`  
*  `<csl-original-publisher-place></csl-original-publisher-place>`  
*  `<csl-original-title></csl-original-title>`  
*  `<csl-page></csl-page>`  
*  `<csl-page-first></csl-page-first>`  
*  `<csl-pmcid></csl-pmcid>`  
*  `<csl-pmid></csl-pmid>`  
*  `<csl-publisher></csl-publisher>`  
*  `<csl-publisher-place></csl-publisher-place>`  
*  `<csl-recipient></csl-recipient>`  
*  `<csl-references></csl-references>`  
*  `<csl-reviewed-author></csl-reviewed-author>`  
*  `<csl-reviewed-title></csl-reviewed-title>`  
*  `<csl-scale></csl-scale>`  
*  `<csl-section></csl-section>`  
*  `<csl-source></csl-source>`  
*  `<csl-status></csl-status>`  
*  `<csl-submitted></csl-submitted>`  
*  `<csl-title></csl-title>`  
*  `<csl-title-short></csl-title-short>`  
*  `<csl-translator></csl-translator>`  
*  `<csl-url></csl-url>`  
*  `<csl-type></csl-type>`  
*  `<csl-version></csl-version>`  
*  `<csl-volume></csl-volume>`  
*  `<csl-year-suffix></csl-year-suffix>`  