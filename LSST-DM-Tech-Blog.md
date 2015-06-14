# Purpose

LSST DM should have a tech blog, apart from the last.org blog. This blog will be a platform for

- highlighting technical challenges and our solutions (and thus building LSST mindshare in the open source and astronomer geek community)
- showcasing tools we've built and short write-ups on how to use them
- announce and debrief DM events, like hack days, meetings or workshops
- announce software releases

I see the blog has being similar in spirit to the tech blogs run by a lot of companies, such as

* [GitHub](https://github.com/blog). Zach Holman [wrote about how GitHub uses GitHub to write their blog](http://zachholman.com/posts/how-github-writes-blog-posts/). I like the rule that whoever makes a feature gets to write the blog post about it. This [Gist shows the types of CI testing that GitHub does on their blog](https://gist.github.com/holman/4bd27ba3950ee2ee79c3).
* [Etsy](https://codeascraft.com)
* [Thoughtbot](https://robots.thoughtbot.com). They also [wrote about their blogging workflow](https://robots.thoughtbot.com/blog-in-markdown-deploy-with-webhooks), (markdown and web hooks).

* [A list of engineering blogs](https://github.com/kilimchoi/engineering-blogs)


# Implementation

We could use Ghost or more barebones static site generators such as Jekyll (ruby) and Pelican (python).

One thing I'd love to have is the ability to submit posts as ipython notebooks in addition to RST or markdown documents. This would make it easy to document code examples, and then provide the user with something they can hack and extend.

Another thing I'd love to do is borrow the continuous integration tech we'll build for the documentation system and use it to also check the ipython notebook posts. Then at the very least we could show a warning via JavaScript when a particular post is no longer compatible with the mainline or versioned releases.

Each blog post should be citable with a DOI and bibtex suggestion.