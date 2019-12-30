The easiest (and recommended) way to install **Prism** on your blog is by following these steps:

1. Open the admin panel of your Ghost instance and head to the _Code injection_ page.

2. Add the Prism stylesheets links to the _Blog Header_ section. For example, you can paste the following lines in order to use the theme _Tomorrow_:

```html
<!-- prism.js -->
<link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.17.1/themes/prism.min.css" />
<link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.17.1/themes/prism-tomorrow.min.css" />
```

You can replace that theme for another you might like. Also you can add the following styles to make it prettier:

```html
<style>
  pre[class*="language-"] {
    margin: 0 0 1.5em !important;
  }
  code {
    text-shadow: none !important;
  }
  .token.operator {
    background: none !important;
  }
  :not(pre) > code[class*="language-"],
  pre[class*="language-"] {
    background: #20262E !important;
  }
</style>
```

3. Add the Prism scripts to the _Blog Footer_ section. For example, you can paste the following lines in order to support HTML, CSS and Javascript syntax:

```html
<!-- prism.js -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.17.1/prism.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.17.1/components/prism-markup.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.17.1/components/prism-css.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.17.1/components/prism-javascript.min.js"></script>
```

Of course you can add [more languages](https://cdnjs.com/libraries/prism) if needed or remove the ones you don't need.