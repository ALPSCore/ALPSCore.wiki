# Website setup

## How to edit the website
The website sources are located in the github repository [alpscore.github.io](https://github.com/ALPSCore/alpscore.github.io). You just clone, modify, push and the website will update. NOTE: if the e-mail associated to your account is not validated, the push will not trigger a website update.

## Github pages
The setup is a standard [github pages setup](https://help.github.com/articles/what-are-github-pages). To debug the states of github pages, you can go on [the settings page of the repository](https://github.com/ALPSCore/alpscore.github.io/settings) and look for the Github pages section. It will tell you whether these is some problem with the synchronization process.

## Domain
The website is setup to be available under [http://alpscore.org](http://alpscore.org) and [http://www.alpscore.org](http://www.alpscore.org) according to the [standard instruction](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages). It boils down to two things:
* Add the CNAME under the DNS records in the domain registrar (namecheap in our case)
* Add a CNAME file in the repository

* Bootstrap
* Jquery scripts for issues and builds
