# Hindsholmgaardbutik

Website for Hindsholm Gårdbutik, the farm shop at Stålbækgård.

## Structure

Static site with no build step.

- `index.html`: the whole site on one page, with its styles, script and translations inside the file
- `images/`: image files, including `marketing/` and `withframe/`
- `indexOLD.html`: the previous version. It uses `css/` and `js/` (Bootstrap and custom files); the current page does not

## Languages

Danish, English and German. Danish is the default. The text is in the `translations` object at the end of `index.html`, and the visitor's choice is remembered in the browser. A text change is made there in all three languages.

## Run locally

There is no build step. From the repo folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.
