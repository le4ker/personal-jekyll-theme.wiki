{ Personal } keeps growing, by fixing bugs and adding new features.

As a result you will probably want to integrate the latest releases into your website, without losing your data (page contents, posts, site configurations and images).

Let myrepo.github.io be your old fork of personal, and personal-jekyll-theme the most recent state of the origin branch and their filesystem layout is

````
/Users/user/dev/git/
                   |myrepo.github.io
                   |personal-jekyll-theme
````

Copy the scripts/integrate-personal into myrepo.github.io, if it doesn't exist and make sure that the scripts directory also exists.

Open a terminal, navigate to myrepo.github.io directory and execute:

````
./scripts/integrate-personal "../personal-jekyll-theme"
````

The script will delete all the theme resources in the myrepo.github.io and replace them with the personal-jekyll-theme's resources.

Note that the script doesn't touch the myrepo.github.io/_config.yml, because it contain's user's data (the site's configuration).
But at in the meantime, there might be additions to the personal-jekyll-theme site config, so make sure to check the diff of the two config files and manually migrate any new changes (newly added variables or removed variables).

A way to see the diff is:

````
cd myrepo.github.io
diff _config.yml ../personal-jekyll-theme/_config.yml
````

In case something goes wrong, don't worry! You can always git hard reset to your myrepo.githu.io HEAD!