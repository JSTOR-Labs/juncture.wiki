[:information_source: User Guide](user-guide)

***

# Visual Essay Quick Start

This is a quick start guide for those that are anxious to get started.

## 1. Sign in to Github

A [Github](https://github.com) account is needed to create a Visual Essay.  If you don't have a Github account yet one can be created from the [Join Github](https://github.com/signup) page.

## 2. Create a Github file with sample Visual Essay text

In this step a Markdown file is created in a Github repository, either an existing repository or a new one created for this quick start.

If a new repository is needed, one can be easily created from the `Repositories` tab on your Github account home page.  From this tab select the green `New` button found in the top-right region of the page.  When creating a Visual Essay in a new repository it is convenient to check the `Add a README file` option on the creation page.  We can then use the auto-created `README.md` file for the Visual Essay content.

If an existing repository will be used for the Visual Essay, navigate to the repository home page and select the `Create new file` option from the `Add file` dropdown menu button found near the top of the page.  If a `README.md` file already exists for this repository a new file name will be needed for the file, otherwise using `README.md` is a good choice.  File names created via the web interface can only contain alphanumeric characters, periods, and hyphens (-).  The new file must include a `.md` extension indicating that its contents are [Markdown](https://guides.github.com/features/mastering-markdown/), for instance `my-new-essay.md`.

Copy and paste the sample text below into the newly created file using the Github text editor.  After the text has been copied into the editor save the file using the green `Commit changes` button located at the bottom of the page.  That's it, we now have a Visual Essay file that can be viewed as an interactive webpage.  To view the rendered version of the essay press the `View as Visual Essay` button displayed at the top of the new file.

Refer to the [Anatomy of a Visual Essay](anatomy-of-a-visual-essay) page for a description of the elements contained in this example essay file.

```html
<a href="https://juncture-digital.org"><img src="https://juncture-digital.org/images/ve-button.png"></a>

<param ve-config 
       title="Girl with a Pearl Earring" 
       banner="https://iiif.juncture-digital.org/banner/?url=https://upload.wikimedia.org/wikipedia/commons/4/47/Bartholomeus_Johannes_van_Hove%2C_Het_Mauritshuis_te_Den_Haag.jpg" 
       layout="vertical">

<!-- Entities discussed throughout the essay are typically defined before the essay text and
     are thus available in all text.  Entity identifiers (QIDs) can be found in either
     Wikipedia or Wikidata (https://www.wikidata.org)> -->
<param ve-entity eid="Q185372"> <!-- Girl with a Pearl Earring painting -->
<param ve-entity eid="Q41264"> <!-- Johannes Vermeer -->
<param ve-entity eid="Q221092"> <!-- Mauritshuis -->
<param ve-entity eid="Q36600"> <!-- The Hague -->

# Sample visual essay

This is a sample visual essay demonstrating a few key features of a visual essay.  Complete [Documentation](https://juncture-digital.org/docs) and helpful [examples](https://juncture-digital.org/examples) are available on the [Juncture site](https://juncture-digital.org).
<param ve-image 
       manifest="https://iiif.juncture-digital.org/manifest/6dd738aed85597cac540ad31dd5818e86ef7f2918c7b43a9eb3123d5538e6e4c">

# Basic usage

## Image

_Girl with a Pearl Earring_ (Dutch: Meisje met de parel) is an oil painting by Dutch Golden Age painter Johannes Vermeer, dated c. 1665. Going by various names over the centuries, it became known by its present title towards the end of the 20th century after the earring worn by the girl portrayed there.[^1]
<param ve-image 
       label="Girl with a Pearl Earring" 
       description="painting by Johannes Vermeer" 
       license="public domain" 
       url="https://upload.wikimedia.org/wikipedia/commons/0/0f/1665_Girl_with_a_Pearl_Earring.jpg">

## Map

The work has been in the collection of the Mauritshuis in The Hague since 1902 and has been the subject of various literary treatments. In 2006, the Dutch public selected it as the most beautiful painting in the Netherlands.
<param ve-map center="Q36600" zoom="11" prefer-geojson>

## Multiple viewers

Multiple viewers may be defined for a single paragraph of text.  The first viewer defined is displayed as the default viewer.  Others are selectable using icons displayed in the top right margin of the paragraph.
<param ve-image 
       manifest="https://iiif.juncture-digital.org/manifest/6dd738aed85597cac540ad31dd5818e86ef7f2918c7b43a9eb3123d5538e6e4c">
<param ve-map center="Q36600" zoom="11">

# References

[^1]: [Wikipedia: Girl with a Pearl Earring](https://en.wikipedia.org/wiki/Girl_with_a_Pearl_Earring)

```
