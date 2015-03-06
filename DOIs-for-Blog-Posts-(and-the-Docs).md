The things we make and say, either through software, data, formal documentation or informal documentation (presentations, or blog posts) should be citable. Being citable is important because people build careers upon citations, but more importantly for us, having citations means that our work is woven into the fabric of scientific literature for ages to come. Or something like that.

# The Twitter Discussion

<blockquote class="twitter-tweet" lang="en"><p>What&#39;s the best way to cite a blog post in an astronomy paper? Is there anything I can do to make my blog more citable?</p>&mdash; Dan F-M (@exoplaneteer) <a href="https://twitter.com/exoplaneteer/status/573143113461583872">March 4, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" lang="en"><p><a href="https://twitter.com/GeertHub">@GeertHub</a> <a href="https://twitter.com/exoplaneteer">@exoplaneteer</a> Word. In the meantime, maybe give your blog posts DOIs. <a href="http://t.co/5YiPjKXj9C">http://t.co/5YiPjKXj9C</a></p>&mdash; Adam Becker (@freelanceastro) <a href="https://twitter.com/freelanceastro/status/573152465685651456">March 4, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" data-conversation="none" lang="en"><p><a href="https://twitter.com/exoplaneteer">@exoplaneteer</a> For the LSST DM tech blog I&#39;m thinking of giving each post a DOI. If you figure a sweet workflow I&#39;d love to see it</p>&mdash; Jonathan Sick (@jonathansick) <a href="https://twitter.com/jonathansick/status/573154847937204224">March 4, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" data-conversation="none" lang="en"><p><a href="https://twitter.com/augustmuench">@augustmuench</a> <a href="https://twitter.com/exoplaneteer">@exoplaneteer</a> Would cross-publishing blog posts to arXiv be crazy?</p>&mdash; Jonathan Sick (@jonathansick) <a href="https://twitter.com/jonathansick/status/573157673551699968">March 4, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" data-conversation="none" lang="en"><p><a href="https://twitter.com/jonathansick">@jonathansick</a> <a href="https://twitter.com/exoplaneteer">@exoplaneteer</a> I&#39;d say not crazy, but arXiv might reject given their increasingly heavy handed moderation.</p>&mdash; August Muench (@augustmuench) <a href="https://twitter.com/augustmuench/status/573157992952172544">March 4, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" data-conversation="none" lang="en"><p><a href="https://twitter.com/jonathansick">@jonathansick</a> <a href="https://twitter.com/exoplaneteer">@exoplaneteer</a> <a href="https://twitter.com/GeertHub">@GeertHub</a> <a href="https://twitter.com/arfon">@arfon</a> whatever it is pls dont let it be pdfs hanging off a URL bc holy sh!tballs that would suck.</p>&mdash; August Muench (@augustmuench) <a href="https://twitter.com/augustmuench/status/573160154633523200">March 4, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" lang="en"><p><a href="https://twitter.com/doug_burke">@doug_burke</a> <a href="https://twitter.com/jonathansick">@jonathansick</a> <a href="https://twitter.com/exoplaneteer">@exoplaneteer</a> <a href="https://twitter.com/GeertHub">@GeertHub</a> <a href="https://twitter.com/arfon">@arfon</a> right. you need a doi AND a fucking trusted repository. or maybe just a trusted...</p>&mdash; August Muench (@augustmuench) <a href="https://twitter.com/augustmuench/status/573585694427385856">March 5, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" data-conversation="none" lang="en"><p><a href="https://twitter.com/augustmuench">@augustmuench</a> <a href="https://twitter.com/doug_burke">@doug_burke</a> <a href="https://twitter.com/jonathansick">@jonathansick</a> <a href="https://twitter.com/GeertHub">@GeertHub</a> <a href="https://twitter.com/arfon">@arfon</a> very nice! I ended up going with <a href="https://twitter.com/ZENODO_ORG">@ZENODO_ORG</a> (<a href="http://t.co/fdAxuaQL1b">http://t.co/fdAxuaQL1b</a>)… acceptable?</p>&mdash; Dan F-M (@exoplaneteer) <a href="https://twitter.com/exoplaneteer/status/573586279817998336">March 5, 2015</a></blockquote> <script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>



# A solution

The solution is to use [http://zenodo.org](). They provide the archival service that ensures what we publish will always be available. In principle one could obtain the blog/docs source from the Zenodo archive, but Zenodo will (I believe) also re-direct readers to the URL of our publication.

We could also created a 'curated community' of LSST to make a de-facto repository for LSST blog posts, docs or presentations.

# Sketch of a citation workflow

Zenodo has a [REST API](https://zenodo.org/dev#restapi-res), meaning that we can build a 'publishing' tool for the blog and docs that mostly automates DOI assignment.

For both the blog and published docs we probably want to embed the DOI string right into the source files since we're (probably) using static file hosting. We can get such a DOI *before publishing* by using the `prereserve_doi` field in the deposition metadata. This will yield the DOI string that our tool can either write into the header YAML of a blog post, some field in the docs metadata. Once the source files are 'baked' we publish the blog/docs to the web and call the Zenodo publish API with our pre-reserved DOI.

# Possible Issues with Zenodo

## Where does the Zenodo URL go?

In `@exoplaneteer`'s example, the Zenodo DOI URL goes to the Zenodo page with the archival repository. The link to the original publication URL is hidden in the content description. It would be good if the link to the original publication were more prominent, or better yet, if the reader could be redirected straight to the original publication.

## Content is Screened by Zenodo

Only research-related content can be stored by Zenodo. It's possible that some blog posts may not be considered 'research.'

## Getting it into ADS

- [Manually submit abstracts to ADS](http://adsabs.harvard.edu/adsfeedback/submit_abstract.html)
- Get ADS to automatically ingest content from a Zenodo Curated group?