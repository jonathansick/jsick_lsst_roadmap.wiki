# Plans

## Basic Documentation Platform

- [Sphinx](http://sphinx-doc.org). This is the best tool out there. Sphinx is extremely configurable and lets us build Sphinx/docutils extensions to provide new restructured text *roles* and *directives* to automate content assembly (e.g., links to JIRA tickets, linking into github history, arxiv.org, ADS, etc.)
- [doxygen](http://www.stack.nl/~dimitri/doxygen/) for C++ API extraction
- [breath](http://breathe.readthedocs.org/en/latest/) to bridge doxygen XML into Sphinx
- [numpydoc](https://pypi.python.org/pypi/numpydoc) for python docstrings. *This implies changing the python documentation stardard*. (An alternative is the Google docstring format, via [Napoleon.](http://sphinxcontrib-napoleon.readthedocs.org/en/latest/)). **Note that this won't be an initial requirement of the documentation system.** The first iterations of the Sphinx documentation will use the doxygen docstrings currently used by the stack.
- We *can't* use Read the Docs since the LSST stack isn't compatible with their build system. **We need to make our own build system and server for documentation.** We should still keep RTD's idea of making multiple versions of the documentation easily accessible.
  * Provide a REST API for documentation version discovery.
  * Developers should also be able to trigger documentation builds, either locally or on the documentation server. GitHub hooks?
  * Documentation builds should be separate from software builds.


## Nice things the documentation system should also have

- **ipython notebooks.**Tutorials should be downloadable ipython notebooks, but also be beautifully/consistently rendered sphinx pages.
- **CI.** All code examples, be they ipython notebooks or inlined code fragments, should be continuously integrated (tested).
- **Custom responsive layout for LSST.** This will be built with Sass/Susy and managed with JS build tools like Grunt/Gulp and Bower. In the beginning we can use the [RTD theme](http://docs.readthedocs.org/en/latest/theme.html), but LSST ought to have its own.
- **Static analysis for the template Sass/HTML/JavaScript styles.** [Use Hound.](https://houndci.com)
- **Static analysis for the prose:** have a linter for words we don't use (e.g. 'calibrate,' not 'detrend'). See also the *English style guide*.
- **An English style guide.** This sounds like it shouldn't be necessary, but I'm convinced it will be crucial for creating unified documentation. This will cover things such as tone, words to use or not, etc.. See the book [Nicely Said](http://www.nicelysaid.co) for background on this field. As an example, [MailChimp has an amazing Voice and Tone style guide](http://voiceandtone.com).
- **Documentation templates.** If documenting a part of the stack is as easy as filling in the blanks, documentation will be much easier for *everyone* to effectively contribute to.
- **A visual style guide.** The *LSST DM Guide* is, and will be, one of many LSST sites. We ought to set up a basic visual language of typefaces, colors, etc. to provide continuity across LSST sites.
- **Crowd sourcing improvements.** A user should be able to report issues with the docs from the docs. For example, one could highlight a passage, an icon appears that lets the user fill out a form to quickly submit a ticket to revise the docs.
- **Citation guidance.** Stack documentation should make it clear how to cite both the stack as a whole, and the individual algorithms inside the stack.
    - The documentatiom itself must be citable, so we should provide citation guidelines.
- **Search.** Sphinx provides build-in client search; should we also provide fast server-side search with [ElasticSearch](http://www.elastic.co), or similar?
    * [Exploring Elasticsearch interview with GitHub](http://exploringelasticsearch.com/github_interview.html)
    * [Elasticsearch Quick-Start Book](https://leanpub.com/elasticsearch-quick-start)

# Unsolved Problems

## What goes where?

Ideally we want documentation to be tied into the source code so that developers will be more likely to keep documentation up to date. More specifically, in each commit the documentation should be considered up-to-date. The downside of this is that it may make the information architecture more difficult. We need to fundamentally figure out what information belongs where. See also Jacob Kaplan Moss' talk on documentation. He suggests that each good documentation is fractal and that a pattern of Tutorials              -Topic Guides-Reference-Trouble-shooting should exist at each hierarchical level of the documentation.

## The Python layer

We need Python API documentation, but this Python largely exists only through SWIG. The result are unpythonic APIs.

- Structures aren't python structures
- Python magics like `__repr__()` don't work
- A strictly Python stack user often needs to read C++ documentation, which can be confusing.
- In an interactive python shell or ipython notebook, the Python docstrings are the first line of documentation; this currently is not useful.

One of my main-takeaways from visiting Tucson and UW is that this *could* be a big problem for the mainstream adoption of the LSST stack.

My idea is to wrap the SWIG wrappers with bespoke, hand-crafted Python functions and classes. We'll make these wrappers pythonic and have proper docstrings *(Or drop SWIG and write the C++ wrappers by hand.)*.  It will be these wrappers that the user perceives as the Python layer of the LSST stack. This initiative would be de-coupled from the documentation effort, however, I see it being a critical design element of the docs and a long-term solution for stack usability.

In the docs, I imagine having a python documentation environment, and a C++ documentation environment. It should be possible for a Python user to never have to look at the C++ documentation. At the same time, the relationship between the layers shouldn't be obfuscated; documentation for a Python class/method/function/etc should always have a link to the corresponding C++ documentation.

I saw the GalSim folks grappling with this [in an Issue](https://github.com/GalSim-developers/GalSim/issues/160). Clearly this needs to be solved.

## A documentation system for many products

From HipChat:

> [Mar-6 7:37 PM] K-T Lim: The sets of people that are installing sims, qserv, and the Science Pipelines may be highly disjoint.
> [Mar-6 7:42 PM] K-T Lim: Also I think it's actually good that each product has its own installation and dependency documentation.  We shouldn't try to put all the sims and qserv stuff on the Science Pipelines/LSST Stack/LSWUG Confluence page.

I imagine some sort of Docs landing page that directs users to documentation for a specific 'product'. Each product gets its own versioning, and probably even its own documentation source repo. However, we need to work out a system such that the documentation can reliably be interlinked. For example the user guide for a web service will always reflect the 'live' product. So if it needs to link to a documentation page in the DM stack, should we by default link to the docs for the current git master of the stack?

The [OpenStack docs](http://docs.openstack.org) may be a good example of how to document a project with many separate products.

# Links

- [The literate python system made by Brian Slatkin for his book](https://github.com/bslatkin/pyliterate)
- [ipython notebooks to markdown with ipymd](https://github.com/rossant/ipymd)
- [Slate API documentation system (beautiful!)](http://tripit.github.io/slate/?shell#introduction)
- [Paw is a Mac App that effectively lets you build living documentation for a REST API](https://robots.thoughtbot.com/document-an-api-with-paw)
- [O'Reilly: Workflow for authorizing with ipython notebooks (Atlas)](http://odewahn.github.io/publishing-workflows-for-jupyter)
- [O'Reilly Atlas technical writing/editing/publishing platform](https://atlas.oreilly.com)
- [KaTeX is a faster web math rendering engine than MathML](https://khan.github.io/KaTeX/)
- Rust is doing some awesome things with community and documentation. We could learn and steal from what they're doing
  - [ChangeLog #151](https://thechangelog.com/151/) with Steve Klabnik and Yehuda Katz. Steve is their point man for documentation and community. They talk about how they're marketing a six-week continuous release cycle after 1.0, how they're building the documentation, and how they're curating their community forums (including Discourse instances).
  - [Rust by Example](http://rustbyexample.com) is a [GitBook](https://www.gitbook.com). I love its sidebar layout with reading history checkmarks.
  - [Rust Book](https://doc.rust-lang.org/book/) by Steve Klabnick.
  - [Public Discourse](http://users.rust-lang.org/) and [internal Discourse](http://internals.rust-lang.org/)
- [Teach, don't tell](http://stevelosh.com/blog/2013/09/teach-dont-tell/) — an epic blog post by Steve Losh on effective documentation.
- [sphinxcontrib.httpdomain](https://pythonhosted.org/sphinxcontrib-httpdomain/) for marking up RESTful APIs. Supports reflection of flask apps too, effectively providing an 'autodoc' for REST.
- [write-good](https://github.com/btford/write-good) a naive linter for english prose. Written in node.js. Also works on the command line.
- [jsdoc-for-sphinx](https://github.com/debrouwere/jsdoc-for-sphinx)

# Notes from talks and blog posts

## Jacob Kaplan Moss: [Writing Great Documentation](http://pyvideo.org/video/403/pycon-2011--writing-great-documentation).

- Why read documentation? There are many disparate users from newbies to experienced users
  - **First contact**: new users
  - **Ongoing eduction** for new and existing users
  - **Support** for existing users
  - **Troubleshooting** for frustrated users
  - **Internals** for developers
  - **Reference** for everyone. Tables, APIs, etc..
- Having multiple users means that documentation needs to be pitched specifically to those groups. *Everything needs to be documented multiple times*.
- What should we document?
  1. Tutorials. Needs to provide win within 30 minutes. But not too easy—don't sugar coat the truth. It should provide a realistic feel for the software.
  2. Topical Guides. For comprehensive understanding.
  3. Reference. Be absolutely complete for *all* public APIs. Jacob says the documentation should be written by people, not automatically generated.
  4. Troubleshooting. FAQs should be FA.
- Documentation is fractal. The tutorial/guide/reference/troubleshooting pattern occurs at each level of the documentation. See also [Jeff Osler-Nixon's 2010 OSCON talk](http://www.oscon.com/oscon2010/public/schedule/detail/14000)

|          | Tutorials                  | Topic Guides          | Reference             | Trouble-shooting |
| -------  | -------------------------- | --------------------- | --------------------- | ---------------- |
| Project  | Tutorials, Getting started | Guides; how-to        | APIs; indexes; search | FAQs, KB         |
| Document | Intro material             | How-to guides         | See also, next steps  | Notes, warnings  |
| Section  | Overview                   | Tasks, examples       | Cross-ref             | Common pitfalls  |
| Element  | Examples                   | Detailed instructions | Cross-ref; api ref    | 'If it failed..' |