To enable the search you have to do the following:

In the Ghost Admin go to **Integrations** and click on the **Add custom integration** button. You can name it as you like but I recommend you name it _Search_.

Then 2 keys will be generated but you only need to copy the **Content API Key**.

**Ghost 4.20.x**

From Ghost 4.20.0 it's now possible to save the Content API Key in the **Site-wide** site settings under the field **Search API key** as shown in the next screenshot:

 ![](https://res.cloudinary.com/edev/image/upload/v1640459237/liebling/CleanShot_2021-12-25_at_20.05.43.png)

Finally save your changes.

**Previous versions**

Head to the **Code injection** menu and paste the following code into the box corresponding to the **Site Header**:

```js
<script>
  const ghostSearchApiKey = 'YOUR_CONTENT_API_KEY_GOES_HERE'
</script>
```

Remember that you have to replace **YOUR_CONTENT_API_KEY_GOES_HERE** with the **Content API Key** that you got in step 2.

Finally click on the **Save** button and refresh your blog page to see the search button.