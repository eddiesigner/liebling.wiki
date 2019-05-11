Liebling integrates perfectly with [Disqus](https://disqus.com), all you have to do is the following:

1. After creating an account in Disqus, you will have to create a new site in the [admin](https://disqus.com/admin) of that platform.

2. You must copy the `shortname` of your new site, this can be found in the preferences of your new site.

![](https://res.cloudinary.com/edev/image/upload/v1557594977/liebling/Screenshot_2019-05-11_General_Settings_-_Disqus_Admin.png)

3. You will have to open with some code editor the `post.hbs` file that is in the folder of the theme and look for the next line:

```hbs
{{!-- If you want to embed comments, this is a good place to do it! --}}
```

4. Now you have to uncomment the code that follows after that line so that it looks like this:

```hbs
{{!-- If you want to embed comments, this is a good place to do it! --}}
<section class="m-comments">
  <div class="m-load-comments">
    <div class="m-load-comments__line"></div>
    <button class="m-icon-button filled as-load-comments js-tooltip js-load-comments" data-tippy-content="Load comments">
      <span class="icon-comments"></span>
    </button>
  </div>
  <div class="m-load-comments__iframe l-wrapper in-comments js-comments-iframe">
    <div id="disqus_thread"></div>
    <script>
      var disqus_config = function () {
        this.page.url = "{{url absolute="true"}}";
        this.page.identifier = "ghost-{{comment_id}}"
      };
      (function () {
        var d = document, s = d.createElement('script');
        s.src = 'https://CHANGETHIS.disqus.com/embed.js';
        s.setAttribute('data-timestamp', +new Date());
        (d.head || d.body).appendChild(s);
      })();
    </script>
  </div>
</section>
```

5. Inside that piece of code look for the next line:

```js
s.src = 'https://CHANGETHIS.disqus.com/embed.js';
```

Replace `CHANGETHIS` with your `shortname`. Then save the file, upload a fresh copy of your theme, and [restart Ghost](https://docs.ghost.org/api/ghost-cli/restart/).