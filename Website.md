# Website setup

## How to edit the website
The website sources are located in the github repository [alpscore.github.io](https://github.com/ALPSCore/alpscore.github.io). You just clone, modify, push and the website will update. NOTE: if the e-mail associated to your Github account is not validated, the push will not trigger a website update.

## Github pages
The setup is a standard [github pages setup](https://help.github.com/articles/what-are-github-pages). To debug the states of github pages, you can go on [the settings page of the repository](https://github.com/ALPSCore/alpscore.github.io/settings) and look for the Github pages section. It will tell you whether these is some problem with the synchronization process.

## Domain
The website is setup to be available under [http://alpscore.org](http://alpscore.org) and [http://www.alpscore.org](http://www.alpscore.org) according to the [standard instruction](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages). It boils down to two things:
* Add the CNAME under the DNS records in the domain registrar ([namecheap](https://www.namecheap.com/) in our case)
* Add a CNAME file in the repository

## Bootstrap
The webpages themselves are built using [Bootstrap](http://getbootstrap.com/), which is a framework that handles cross-browser/device page layout. [Here](http://getbootstrap.com/components/) you can see examples of things it can do, and can copy paste accordingly.

## JQuery
[JQuery](https://jquery.com/) is used to connect to Github and Cloudbees to pull issue/milestone/job information and populate the web page. The scripts modify the web page adding tables and sections based on the query result

## Dashboard
The logic of populating the page with the dashboard is located in the [githubUtil.js](https://github.com/ALPSCore/alpscore.github.io/blob/master/githubUtil.js) javascript library. The webpages simply links and calls the two main functions. See more documentation in the library itself.

## Issues
The issues displayed on the main page are organized as follows:
* One panel for each open milestone, with both open and closed issues for that milestone. (The panel disappears once the milestone is closed)
* One panel with all the open issues marked as ongoing. (The issues go away once they are closed)
If an issue is both marked as ongoing and associated with a milestone, it will appear more than once.

## Jenkins jobs
The list of jobs shown on the main page is the list of jobs available in the [ALPSCore Jenkins view](https://alpscore.ci.cloudbees.com/view/ALPSCore/). Adding and removing jobs there will change the list on the web site as well. To add and remove jobs login to Cloudbees, go to the view and click on Edit View on the left side.
