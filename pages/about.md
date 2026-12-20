---
title: About
layout: about
permalink: /about.html
# include CollectionBuilder info at bottom
credits: false
# featured-image value can be one objectid for a photo object in this collection, a relative path to an image in this project, or a full url to any image. If left blank, no featured image will appear at top of About page.
about-featured-image: https://f005.backblazeb2.com/file/BGLetters/newblue5.png
# set background-position for featured image, "center", "top", "bottom"
position: center
# major heading to display over featured image
heading: About Betty Gray's Letters
# paragraph text below heading in featured image
sub-heading: 
# additional padding added to the feature to increase size. Give value in em or px, e.g. "5em".
padding: 6em
# Edit the markdown on in this file to describe your collection
# Look in _includes/feature for options to easily add features to the page
---

## About Betty Gray's Letters

This digital collection features letters sent and received by my wonderful grandmother, Betty Gray Brown from 1947-1961. My goal for the project is to make the letters more accessible to her. Through this digital database, she can use search terms, filters, locations, or dates to find whichever letter she wants quickly and easily.

## Methods

This project duration was from March - December of 2026. The project's basic steps of progression were:

- Scanning the letters
- Parsing the data in Google Sheets
- Research into sustainable/lasting building methods for static sites without AI and free image hosting
- Formatting the data for it to be readable by CollectionBuilder
- Identifying the sender for each letter, often via handwriting analysis
- Individually editing each page (5,000+!) 
- Alphabetically organizing each physical letter for easier retrieval

This database was built using [CollectionBuilder-CSV](https://github.com/CollectionBuilder/collectionbuilder-csv). The files are hosted for free on [BackBlaze](https://www.backblaze.com). The original heavy scans are not hosted due to hosted storage constraints. 

[CollectionBuilder](https://github.com/CollectionBuilder/) is an set of open source tools for creating digital collection and exhibit websites that are driven by metadata and powered by modern static web technology.
See [CB Docs](https://collectionbuilder.github.io/cb-docs/) for detailed information.

{% include feature/image.html objectid="https://f005.backblazeb2.com/file/BGLetters/miscellaneous-p26.jpg" width="75" %} 

<!-- IMPORTANT!!! DELETE this comment and the include below when you are finished editing this page for your collection. The include below introduces about page features. They will show up on your collection's about page until you delete it.  -->
{% include cb/about_the_about.md %} 
