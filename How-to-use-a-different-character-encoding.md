The fonts used in this theme support Latin characters by default, this means that they support languages such as English, Spanish, Italian, French, German, Portuguese, among others. In most cases this is more than enough and you can skip this guide ;)

However, if the content of your blog is written in languages that are derived from Cyrillic (Russian, Ukrainian, Serbian, etc.) or in Vietnamese, then your blog will have to load a different version of the fonts. Fortunately this theme includes different font files for the following character encodings:

* [Latin (default)](https://en.wikipedia.org/wiki/ISO/IEC_8859-1)
* [Latin extended](https://en.wikipedia.org/wiki/Latin_Extended-A)
* [Greek](https://en.wikipedia.org/wiki/ISO/IEC_8859-7)
* [Cyrillic](https://en.wikipedia.org/wiki/Cyrillic_script)
* [Vietnamese](https://en.wikipedia.org/wiki/VSCII)

If you want to change the character encoding so that the text in your content is displayed correctly, follow these steps:

1) Unzip the theme folder `liebling.zip`.

2) Open with some text editor the file `default.hbs` that is included in the theme folder.

3) Search and replace all the matches of `latin/` with `latin-ext/` or `greek/` or `cyrillic/` or `vietnamese/`.

For example, if you want to use Cyrillic because your content is written in Russian, then the relevant part should look like this:

```css
    /* source-sans-pro-regular */
      @font-face {
        font-family: 'Source Sans Pro';
        font-style: normal;
        font-weight: 400;
        font-display: swap;
        src: local('Source Sans Pro Regular'), local('SourceSansPro-Regular'),
            url("{{asset 'fonts/source-sans-pro/cyrillic/source-sans-pro-regular.woff2'}}") format('woff2'),
            url("{{asset 'fonts/source-sans-pro/cyrillic/source-sans-pro-regular.woff'}}") format('woff');
      }

      /* source-sans-pro-600 */
      @font-face {
        font-family: 'Source Sans Pro';
        font-style: normal;
        font-weight: 600;
        font-display: swap;
        src: local('Source Sans Pro SemiBold'), local('SourceSansPro-SemiBold'),
            url("{{asset 'fonts/source-sans-pro/cyrillic/source-sans-pro-600.woff2'}}") format('woff2'),
            url("{{asset 'fonts/source-sans-pro/cyrillic/source-sans-pro-600.woff'}}") format('woff');
      }

      /* source-sans-pro-700 */
      @font-face {
        font-family: 'Source Sans Pro';
        font-style: normal;
        font-weight: 700;
        font-display: swap;
        src: local('Source Sans Pro Bold'), local('SourceSansPro-Bold'),
            url("{{asset 'fonts/source-sans-pro/cyrillic/source-sans-pro-700.woff2'}}") format('woff2'),
            url("{{asset 'fonts/source-sans-pro/cyrillic/source-sans-pro-700.woff'}}") format('woff');
      }
```

4) Save the file.

5) Zip the theme folder again and upload it to your Ghost instance.