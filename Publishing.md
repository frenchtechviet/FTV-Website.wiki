# Publishing Guidelines

1. The file name should match the content and ideally be SEO-friendly so others can find it easily
2. The format for the file name should contain the year and month in the following format: `YYYY-MM-the-news-title-here`, so that:
    1. All files are properly organized by according posting year / month pair
    2. The publishing month is displayed in the URL to make it easy to spot the relevancy of the article
3. If you upload images there are a few things to pay attention to
    1. You can upload them in the `/static/uploads/` folder
    2. If you upload them for a post, it's better to upload them in a folder that's specific to your post, such as `/static/uploads/posts/2020-09-this-post-name`
    3. *Size limits*
        1. As much as possible (99% of the cases), limit yourself to an ~850x600 image, unless it impacts the display quality in a significant manner
        2. As much as possible, try to limit images to a size of 100KB each, to respect others bandwidth and display experience, unless it impacts the display quality in a significant manner. A good way to optimize your images is an image batch optimizer app such as [ImageOptim](https://imageoptim.com/mac) - for mac.

# Images

## For the website template

Upload images to the `/static/uploads` folder and use them using the structure `<image src="/uploads/path/to/your/image.png"/>`.

## For a post

if you upload images for a post, upload them in a folder under `/static/uploads` that's specific to your post, such as `/static/uploads/posts/2020-09-this-post-name`

Then refer to them as `/static/uploads/posts/2020-09-this-post-name`

To use an image in the content of a post text, simply use the following syntax:

`![image alt text](/uploads/logo/logo_large.png)`

## Uploading

To upload, you need to create a new branch with a name that is relevant to what you are trying to achieve, make sure the files you are trying to upload respect the publishing guidelines, then drag & drop them in the `/static/uploads/[path/to/the/right/folder]`. 

Here are the 2 steps it take in video.

Moving the files in the right folder (look at the folder name):

![First Step, move files to the right folder](https://github.com/frenchtechviet/FTV-Website/raw/master/.github_content/uploading-tutorial-copy-to-folder.gif)

Then commit the files in your branch:
![First Step, move files to the right folder](https://github.com/frenchtechviet/FTV-Website/raw/master/.github_content/committing_files.gif)

Then make a merge request so we can review and merge the changes.

# Publishing Tools

## Shortcodes

### Buttons

If you want to add a button to the content, you can. There is a shortcode that was added to that effect. You can use it by typing the following in the markdown content:

`{{< button link="https://google.com" text="Download the kit">}}`

This will create the following button: 

![Button shortcode](https://github.com/frenchtechviet/FTV-Website/raw/master/.github_content/button-shortcode.png)

You can also pass a type to change the color of your button. The types are one of the following:
* primary
* secondary
* success
* danger
* warning
* info
* light
* dark
* link

To add the type, simply add the following shortcode:

`{{< button type="success" link="https://google.com" text="Download the kit">}}`

Here's what the button will look like:

![Success button](https://github.com/frenchtechviet/FTV-Website/raw/master/.github_content/button-shortcode_success.png)

(for more information, see Bootstrap button types [here](https://getbootstrap.com/docs/4.0/components/buttons/) )

