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

This digital collection features letters sent and received by Betty Gray Brown from 1947-1961. My goal for the project is to make my grandmother's letters more accessible to her. By making a digital database of her letters available to her, she can use search terms, filters, locations, and dates to find whichever letter she wants quickly and easily.

## Methods

This project duration was from March - December of 2026. It is built using [CollectionBuilder-CSV](https://github.com/CollectionBuilder/collectionbuilder-csv). The project's basic steps of progression were:

- Scanning the letters
- Parsing the data in Google Sheets
- Formatting the data for it to be readable by CollectionBuilder
- Identifying the sender for each letter, often via handwriting analysis
- Individually editing each page (5,000+!) 
- 

The files are hosted on [BackBlaze] (https://secure.backblaze.com/b2_buckets.htm). The original heavy scans are not hosted due to hosted storage constraints. 

[CollectionBuilder](https://github.com/CollectionBuilder/) is an set of open source tools for creating digital collection and exhibit websites that are driven by metadata and powered by modern static web technology.
See [CB Docs](https://collectionbuilder.github.io/cb-docs/) for detailed information.

{% include feature/image.html objectid="demo_001" width="75" %} 

<!-- IMPORTANT!!! DELETE this comment and the include below when you are finished editing this page for your collection. The include below introduces about page features. They will show up on your collection's about page until you delete it.  -->
{% include cb/about_the_about.md %} 
