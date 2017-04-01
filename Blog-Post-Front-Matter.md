### The list below describes the front matter that can be used on blog posts

* `title` (required)
* `layout` (required) - must be set to `post` for blog posts
* `categories` (required) - to show in the "latest blog posts" sidebar, this must be include `news` and should be a list (see below)
* `excerpt` - short description, used in the meta description at the moment and may be added to the site content
* `date` - if set to a future date the post will not show on the website
* `author`
* `tags` - a list of tags (see below)

You're not restricted to only this list, but the ones listed above show a combination of those that are required for use across the wider site. 

### Lists

In the front matter, lists for categories and tags should be done as below (note the tabbed indentation of the list)

    categories: 
        - general
        - news
    tags:
        - odi
        - learning
        - education
        - open data
 