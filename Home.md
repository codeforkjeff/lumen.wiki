This is the central point for tracking the status of [Lumen](https://github.com/codeforkjeff/lumen) development. Please check back often for updates.

## Current Status

At the moment, Lumen is a proof of concept. Expect major changes and flux. There are large areas of functionality that need to be ported. There is a lot of code clean up, reorganization, and refinement that needs to be done.

## Complete or Mostly Complete Features

* Basic search
* Search bar
* Sort and per page widgets
* Pagination
* Facet browsing
* Item view
* Custom templates based on viewtype/format

## Features Missing/To-be-ported

From highest to lowest priority:

* Sessions (store in database, use Slick)
* Authentication
* Top menu bar (navigation actions)
* Saved searches
* Search history
* Tools (document and collection actions)
* Export
* FieldPresenters
* Review/document system of template overrides
* Grouped Solr responses
* Atom/RSS feed
* OpenSearch
* Did you mean
* Bookmarks (not a popular feature?)
* Test suite

## Other TODOs

Many of these are cross-cutting concerns. From highest to lowest priority:

- compose Actions to get DRY for some behaviors: benchmarking
- fill out configuration options
- a lot of classes can/should probably be traits
- figure out cleaner separation of Presenter responsibilities (the blacklight helpers have a lot of cross dependencies among them)
- refactor FacetFieldConfig into case classes for various kinds of facets, use pattern matching in 'helper' methods for polymorphism
- JSON responses
- use render(RenderParams) in templates everywhere
- move more code from templates into .scala files
- look for TODO tags everywhere
- figure out how to make scalate precompile templates when runnning "sbt dist"
- figure out a way for application project to add their own .css and .js files
- refactor package names/structure
- figure out how to handle reversing routing in a way that supports Controller subclasses
- Use Option instead of null checks everywhere
- create an Activator template or some other way for users to generate their own Lumen projects
- better utilize other scala language and play framework features
- some class constructors take overly broad types, like a RequestContext, when the it really only needs a Map of parameters. Narrow these down. Overload the singleton object's apply(), so we get convenience of using broad types in some constructors, but don't prevent the class from being used in non-web-app contexts (unit tests, scripts, background jobs, etc.)
- design a coherent system for plugins and extensions to Lumen
- refine i18n messages file(s)

## Advanced TODO

De-couple from Solr, support other search backends

Indexing?

## Notes on Architecture & Porting Decisions

* Based on Blacklight 6.7.2ish
* jquery upgraded from 1.12.4 to 3.1.0
* Lumen uses the solrj library, and is tightly coupled with it. There
  are no abstract Repository or Document classes right now; we pass
  around SolrDocument instances.
* Templates are ported 1:1 in most cases
* Rails helper modules are ported as 'presenters' and other classes
  that model the application logic
* We use Scalate instead of Twirl for templates, because it's easier
  to do overrides via template paths (I'm not sure this is possible at
  all with Twirl). Unfortunately, this introduces a runtime
  dependency.
* We use Dependency Injection for Config and LumenApp; not sure what
  else should be injected
* Customizability is a high priority: should be able to customize
  Lumen by setting options in Config, plugging in your own subclasses
  in Config, and overriding templates.
* For customizability, calls to render() in templates should never
  reference template paths directly, but use RenderParams created by
  overrideable classes instead.
* Actions are not just templates, but proper data model objects: see
  DocumentAction
* Deliberately omitted/not ported: TurboLinks functionality

