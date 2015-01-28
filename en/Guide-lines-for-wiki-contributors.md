# Without git experience

You will see edit buttons on wiki pages when signed in. Please only edit existing pages. Create [issues] or email to ask for new pages, rename pages or change the footer or sidebar.


# With git experience

Create a fork of the project with the web interface. Note the different repositories for code and wiki pages, the URL for local clones sits below the side bar. Don't work on topic branches as the master branch corresponds with the wiki pages of your fork. In case you really messed up, you can rename the master branch (public and local) and checkout a fresh master form the original project. 

A practical workflow is to create and rename pages in the appropriate folder (one per language) of you local clone and push the changes, and edit and preview the content of the pages on the wiki pages of your fork and pull the changes. Create [issues] or use email for wiki-pull requests.

[issues]: https://github.com/jo-pol/DiBL/issues

# Translating the wiki pages

Do not translate the guidelines for developers nor wiki editors. We need a common language to communicate. The background articles are less important for users of the tools. 

It appears that translations act as thorough reviews of the original pages. Don't hesitate to question anything. Feedback usually leads to improvement of the original wiki pages or even the code.


# Edit mode

The default edit mode for wiki pages on GitHub is markdown. With markdown the web-interface provides help with a toolbar. Many English pages have the poorly supported [mediawiki] edit mode. They were imported from the former [GoogleCode] version of the project. Syntax help is harder to get, but the pages get a TOC for free.

[GoogleCode]: http://dibl.googlecode.com
[mediawiki]:  https://help.github.com/articles/supported-mediawiki-formats/

# Avoid identical page names

It is possible but not wise to create two pages with identical names. It would cause similar problems as for side bars. For example an "Introduction" page might get the same name in English and French. Extend such a page name or choose something else to make it unique.

# Side bar and footer confusion

The pages are organized into a folder per language. The web interface does not work with folders. This has a few consequences:
* Creating a new page, renaming a page or changing the edit mode of a page causes a page without a footer and sidebar. Do not create the sidebar or footer. 
* You might get the wrong sidebar when trying to edit one. In that case you can get the proper content with the URL's below. Save it with your changes as a new page.
  * https://raw.githubusercontent.com/wiki/jo-pol/DiBL/fr/_Sidebar.md
  * https://raw.githubusercontent.com/wiki/jo-pol/DiBL/fr/_Footer.md
  * https://raw.githubusercontent.com/wiki/jo-pol/DiBL/en/_Sidebar.md
  * https://raw.githubusercontent.com/wiki/jo-pol/DiBL/en/_Footer.md

In both cases contributors will receive notifications about your change. They know how to work with a desktop clone and move the changed/new page into the proper folder.

# Short histories

Wiki pages may have a much longer history than the number of revisions suggest. Sadly the web-interface does not provide an easy way to follow the history of a single file. With a local git clone you can get the full history with ``git log --follow folder/file``

# Cached images

Images are used via a permanent cache. A new version of an images requires a new link. 

This is not a even ready recipe for techies, but a reminder. Replace `master` in the https://rawgit.com/ URL by the SHA of the commit, or something like that.

Images from the wiki use the path: `wiki/jo-pol/DiBL/images/`  
Images from the code use the path: `jo-pol/DiBL/master/`
