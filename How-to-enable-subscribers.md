## Ghost 3

To enable subscribers to your blog you have to do the following:

In the Ghost control panel go to **Labs** and enable the option **Members**.

_Please note that you do not need to connect a Stripe account for it to work._

After that you still have to do a couple of things:

1. Unzip the theme folder.

2. Head to the **Labs** page, scroll to the bottom and press the button `Upload routes YAML`, then choose the file `routes.yaml` that is located in the root of the theme folder.

3. You have to create the following page in the admin panel:

| Title        | Page URL      |
|:------------:|:-------------:|
| Newsletter | https://YOUR_SITE_URL/**newsletter** |

Please make sure that the last part of the url matches its respective path in the `routes.yaml` file, otherwise it will not work.


***


## Ghost 2

To enable subscribers to your blog you have to do the following:

In the Ghost control panel go to **Labs** and enable the option **Subscribers**.

![Subscribers option](https://res.cloudinary.com/edev/image/upload/v1557406239/liebling/Screenshot_2019-05-09_Settings_-_Labs_-_Liebling_Theme.png)