# Markdown cheat sheet

* [1.0 Headings](#10-headings)
* [2.0 Lists](#20-lists)
  * [2.1 Unordered lists](#21-unordered-lists)
  * [2.2 Ordered lists](#22-ordered-lists)
* [3.0 Links](#30-links)
  * [3.1 External links](#31-external-links)
  * [3.2 Links to other GitHub documents](#32-links-to-other-github-documents)
  * [3.3 Links to headings within the same GitHub document](#33-links-to-headings-within-the-same-github-document)
* [4.0 Images](#40-images)


## 1.0 Headings

Use 1-6 hash marks (#) at the beginning of a heading. The number of hash marks used corresponds to the equivalent HTML header. A space is required between the final hash mark and the heading.

For example, the headings used in this post are encoded like this:

```
# Markdown cheat sheet
## 1.0 Headings
### 2.1 Unordered lists
```

## 2.0 Lists

### 2.1 Unordered lists

Use an asterisk (*) followed by a space to create a bulleted list. Use the tab key to indent the asterisk to create a sub-list. A blank line is required both before and after the list.

For example:

``` 
    * Item one
    * Item two
        * Sub-item one
```

The above example will display like this:

* Item one
* Item two
   * Sub-item one

### 2.2 Ordered lists

```
1. Item one
2. Item two
   1. Sub-item one
3. Item three
```

The above example will display like this:

1. Item one
2. Item two
   1. Sub-item one
3. Item three

*Note:* The numbers used in creating an ordered list don't actually matter. For example, the following:

```
1. Item one
1. Item two
1. Item three
```

will still display like this:

1. Item one
1. Item two
1. Item three

## 3.0 Links

### 3.1 External links

To create a link to an external site, use the following syntax: `[hyperlinked text](<www.websiteAddress.com> "www.websiteAddress")`

For example, the following was used to create this link to [Emory University](<www.emory.edu> "www.emory.edu"):

```
The following was used to create this link to [Emory University](<www.emory.edu> "www.emory.edu").
```

The text contained within speech marks will appear if a user hovers over the linked text.

### 3.2 Links to other GitHub documents

To create a link to another GitHub document, use the following syntax: `[hyperlinked text](path/to/GitHub/document)`

For example, when linking to a page within the same repository, like [01-Overview of Archival Processing](https://github.com/rose-collectionservices/collection-services-manual/tree/master/01-OVERVIEW%20OF%20ARCHIVAL%20PROCESSING#overview-of-archival-processing), the following syntax should be used:

```
when linking to a page within the same repository, like
[01-Overview of Archival Processing](/01-OVERVIEW%20OF%20ARCHIVAL%20PROCESSING),
the following syntax should be used
```

*Note:* When a file name contains spaces, use `%20` in place of the space (as in the above example).

### 3.3 Links to headings within the same GitHub document

To create a link to a heading within the current GitHub document, us the following syntax: `[hyperlinked text](#heading)`.

For example, this link to [section 1.0](#10-headings) of this document is encoded like this:

```
[section 1.0](#10-headings)
```

*Note:* In the second set of parentheses, remove any punctuation, replace spaces with a hyphen (-), and user all lower caps.

