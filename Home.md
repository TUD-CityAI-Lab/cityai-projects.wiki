This repository hosts the CityAI Lab Projects Website.
To view the website please visit [cityai-lab.nl](https://cityai-lab.nl/).

# Introduction
The website is based on Jekyll, which transforms simple markdown and HTML pages into stylised HTML.
The deployment to GitHub Pages is automated through GitHub Actions.

# How to make changes
Changes can be made locally after pulling the repository or directly in the browser.

## Making changes locally on your own PC
When you work on the website locally, you can preview changes without immediately updating the website for everyone.

If you work on the website for the first time, you need to [install Ruby](https://www.ruby-lang.org/en/documentation/installation/) and the Ruby package [Jekyll](https://jekyllrb.com/) (`gem install bundler jekyll`). Clone the repository: `git clone git@github.com:TUD-CityAI-Lab/cityai-projects.git`. You may have to run `bundle install` to install dependencies.

Everytime before you work on the website changes you should pull changes made by others: `git pull`

Then, start jekyll to be able to see your local version of the website in your browser: `bundle exec jekyll serve`
Jekyll should output the server address (usually http://127.0.0.1:4000) for the local website.

Jekyll automatically recompiles when you save changes. Refresh the local website in your browser to see the changes.

Once you are done with your changes, add, commit, and push the changes with git. This automatically triggers an update of the website via [GitHub Actions](https://github.com/TUD-CityAI-Lab/cityai-projects/actions).

## Making changes directly on GitHub
The easiest way to make changes to the website is via the integrated web editor in GitHub. See the official [documentation on editing files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files) on Github. You can [create new files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) in a similar fashion.

## Understanding layouts
We use a specific layout, including the logo and colours of the CityAI Lab. Each page needs to refer to a layout that uses theme.
This is done by adding a the following code the very top of a file (.html or .md):
```
---
layout: default
Title: “Title is displayed in the browser tab and google search results”
---
```

Currently, only one layout with the name "default" exists. If the layout is not specified, the website will not contain our website design, header, and footer.

Each page should also specify a title which appears in the search results and the browser tab. A suitable title could be the name of the project.

## Folder structure and URLs
Folder and file names directly influence the URL under which they can be found in the browser. It is best to avoid .html in the URL as this doesn't add semantic meaning and only makes the URL longer. To do so, we work with index.html or index.md files: An index file the default file (page) for a folder. Thus, the index.html in the root of this directory corresponds to cityai-lab.nl/. The file publications/index.html corresponds to cityai-lab.nl/publications.

URLs should not contain spaces, use hyphens (-) instead.

Folders and files starting with an underscore (_) or dot (.) are ignored and not deployed to the website. _Note that such files are still publicly accessible through the repository!_

## Images and internal links to other pages
Paths to images or other pages within our website should be defined relative to the root directory. Absolute paths lead to problems when the website is viewed locally, as the URL is different. We use a Jekyll command to automatically convert relative_urls to the correct absolute URL.

Define an internal URL as follows: `{{ 'ai-choice-modelling/' | relative_url }}`

The two bracets indicate a Jekyll code block. The code block starts with a relative path as a string, followed by the command "relative_url". 

Example for an internal link (HTML):
```
<a href="{{ 'ai-choice-modelling/' | relative_url }}">Choice modelling with AI</a>
```
_Note that index.md is omitted in the URL_

Example for an internal link (Markdown):
```
![Choice modelling with AI]({{ 'ai-choice-modelling/' | relative_url }})
```

Example for an image (HTML):
```
<img src="{{ 'noise-pollution-and-perception/images/sensor_noise_mapping.jpg' | relative_url }}">
```

Example for an image (Markdown):
```
_![Noise mapping with smart sensors]({{ 'noise-pollution-and-perception/images/sensor_noise_mapping.jpg' | relative_url }})_
```

Links to external websites do not need to be defined with a relative_url:
```
<a href="https://en.wikipedia.org/wiki/Bark_scale">Bark</a>
```

# List of publications
The [list of publications](https://www.cityai-lab.nl/publications) is automatically updated every Monday.
The list is based on a Scopus search query, which can be found under _automation/update_publications.py. The script is executed via GitHub Actions. Scopus does not return the authors for the papers as GitHub Actions is not part of the University Network (and therefore not covered by the Scopus subscription). The authors for each paper are queried separatly from crossref by its doi. Papers which cannot be found on crossref will be ignored.

An update of the list can also be triggered [manually with GitHub Actions](https://github.com/TUD-CityAI-Lab/cityai-projects/actions/workflows/publications.yml).