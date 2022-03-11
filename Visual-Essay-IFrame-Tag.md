The IFrame tag (ve-iframe) is used to embed any arbitrary web page into the visualization viewer. This can include other viewers of books and images such as Google Books, articles, and even games.

Below is an example of the iframe component with a Google books source url:

<img src="https://github.com/JSTOR-Labs/juncture-digital/blob/main/images/iframe-example.png" height="600">

## Syntax
```html
<param ve-iframe>
```

## Options
- __src__:  The URL to embedded source.

## Usage examples
```html
<param ve-iframe src="https://books.google.co.uk/books?id=aHlVAAAAcAAJ&pg=PA569&output=embed">

<param ve-iframe src="https://www.npr.org/">
```

**Please visit this [page](https://juncture-digital.org/examples/iframe/) for more examples and demonstrations.**