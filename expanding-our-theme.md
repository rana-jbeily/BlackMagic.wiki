For more details about this topic you may find the updated documentation here.
https://developer.wordpress.org/themes/basics/template-hierarchy/

also this is an image that will explain exactly what we are talking about.
![Screenshot-2019-01-23-00 20 04](https://github.com/rana-jbeily/BlackMagicTheme/assets/8089881/f2d943bb-b438-4ca6-a054-9d794d217bdb)


## For static pages:
* page.php trumps index.php when looking at a static page
* home.php trumps index.php and page.php when the main blog post listing is viewed
* front-page.php trumps index.php and home.php when the front page is

## being viewed, whether that's a static page or the blog post listing
* A custom template page-slug or page-ID page, such as page-about.php,
* when selected through the page's Administration panel, trumps index.php
* and page.php

## For individual posts and attachments:
* single.php trumps index.php when an individual post or attachment is viewed.
* single-post_type.php trumps single.php when used with a custom post
* type. 

#### For example, if you were using a post type of product, you would set up a
template file called single-product.php for viewing individual product details.
This can be useful if you want to display different metadata or have a different
layout for custom post types.

#### single-attachment.php trumps single.php when an attachment is viewed.
In turn, attachment.php trumps single-attachment.php

#### A custom MIME_type page trumps attachment.php when attachments of a
* given MIME_type are viewed. For example you could use image.php or video.
* php for displaying each of these types of attachment.
* For archives which list posts or search results:
* archive.php trumps index.php when a category, tag, date, or author listing
* is viewed.
* search.php trumps index.php when the results from a search are viewed.
* category.php trumps archive.php when a category listing is viewed.
* taxonomy.php trumps archive.php when a taxonomy listing is viewed.
* A custom category-ID page trumps category.php. To set up a category listing
* page you can either use the category ID (which would give you a category-12.
* php filename, for example), or you can use the category's slug (which would give
* you an example filename of category-featured.php).
* tag.php trumps archive.php when a tag listing is viewed.
* A custom tag-tagname page, such as tag-reviews.php, trumps tag.php.
* www.it-ebooks.info

* author.php trumps archive.php when a list of posts by an author is viewed.
* date.php trumps archive.php when a list of posts for a given date is viewed.
* And finally, when the server can't find the page or post:
* 404.php trumps everything else when the URL address finds no existing content.
* You can use this to display some custom content for 404 pages, such as an error
* message and search box.