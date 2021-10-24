## Ghost 4

In Ghost 4 the Members feature is enabled by default, that means you don't have to do anything to enable the Newsletter form.

If you disable the Members feature, the Newsletter form will be removed automatically.

## Ghost 3

To enable the newsletter on your site you must go to the Admin panel, click on the menu _Labs_ and then enable the option _Members_.

![enter image description here](https://res.cloudinary.com/edev/image/upload/v1591025605/weiss-pro/Screenshot_2020-06-01_at_17.32.55.png)

The other options are irrelevant for the newsletter so don't worry about them.

If for any reason you wish to remove the newsletter form follow the steps below:

1. Head to the Ghost Admin and click the settings button.

2. Head to the Code injection page

3. Paste the following code in the Site Header block:

```html
<script>
  const disableNewsletter = true;
</script>
```

4. Save your changes.


## Newsletter page

To create the page for the Newsletter please click on _Pages_ in the navigation menu and then click on the _New page_ button.

You can assign any title you want to that page and you don't need to add content to it.

Since Ghost generates the slug automatically based on the page title, you must make sure that the value of the _Page URL_ field **matches** the one in the table bellow, otherwise you have to change it manually.

| Page        | Slug   |
|:------------:|:-------------:|
| Newsletter | **newsletter** |

If you want to have a link for the **Newsletter** page in the main menu you can add the following link in the _Navigation_ section of the _Design_ page in the Admin Panel:

| Label        | Page URL      |
|:------------:|:-------------:|
| Newsletter | https://YOUR_SITE_URL/**newsletter** |

Replace `YOUR_SITE_URL` with your own site url.