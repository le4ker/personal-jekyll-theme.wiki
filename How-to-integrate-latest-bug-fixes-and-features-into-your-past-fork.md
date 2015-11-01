{ Personal } keeps growing, by fixing bugs and adding new features.

As a result you will probably want to integrate the latest releases into your website, without losing your data (page contents, posts, site configurations and images).

Let myrepo.github.io be your old fork of { Personal }, personal-jekyll-theme the most recent [release](https://github.com/PanosSakkos/personal-jekyll-theme/releases) of { Personal } and they are cloned in your local file system like this:

````
/Users/user/dev/git/
                   |myrepo.github.io
                   |personal-jekyll-theme
````

Copy the personal-jekyll-theme/scripts/integrate-personal into myrepo.github.io/scripts.
If myrepo.github.io/scripts doesn't exist, create it.

Open a terminal, navigate to myrepo.github.io directory and execute:

````
./scripts/integrate-personal "../personal-jekyll-theme"
````

The script will delete all the theme resources in the myrepo.github.io and replace them with personal-jekyll-theme's.

Note that the script doesn't touch the myrepo.github.io/_config.yml, because it contains user's data (his/her site's configuration).
But there might be additions to the personal-jekyll-theme site config, so make sure to check the diff of the two config files and manually migrate any new changes (newly added variables or removed variables).

A way to see the diff is:

````
cd myrepo.github.io
diff _config.yml ../personal-jekyll-theme/_config.yml
````

In case something goes wrong, don't worry, you can always git hard reset to your myrepo.githu.io head 😄

````
cd myrepo.githu.io
git reset HEAD --hard
````

