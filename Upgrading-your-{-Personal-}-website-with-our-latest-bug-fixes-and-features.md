{ Personal } keeps growing, by fixing bugs and adding new features.

As a result you will probably want to integrate the latest releases into your website, without losing your data (page contents, posts, site configurations and images).

Let myrepo.github.io be your past fork of { Personal }, personal-jekyll-theme the most recent [release](https://github.com/PanosSakkos/personal-jekyll-theme/releases) of { Personal } and they are cloned in your local file system like this:

````
/Users/user/dev/git/
                   |myrepo.github.io
                   |personal-jekyll-theme
````

Copy the /personal-jekyll-theme/scripts/integrate-personal into /myrepo.github.io/scripts.

Open a terminal, navigate to myrepo.github.io directory and execute:

````
./scripts/integrate-personal
````

The script will delete all the theme resources in the myrepo.github.io and replace them with personal-jekyll-theme's.
Your site configuration, posts, images and sass variables will not be affected by the script.

In case something goes wrong, don't worry, you can always git hard reset to your myrepo.githu.io's head :wink: 

````
cd myrepo.github.io
git reset HEAD --hard
````

# Versioning

A major version will break backwards compatibility. 
Which means that you will not be able to integrate the latest { Personal } features by just running the integration script. Starting with version 4.0.0, there will be instructions with each new major release on how to integrate manually.

A minor version update (i.e. past fork on 4.0.0 and latest version of { Personal } is 4.1.2) will be able to be integrated by just running the integration script.

## Upgrading from version 4 to 5

If you want to upgrade your { Personal } website from version 4 to 5, after running the integration script, you need also to remove jemoji from the gems in you site config, as shown here:

![jemoji](https://dl.dropboxusercontent.com/u/8522559/personal-jekyll-theme/bugs/jemoji.png)