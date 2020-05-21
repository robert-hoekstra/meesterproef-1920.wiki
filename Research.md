A lot of research needs to be done to fully understand the problem and the solution that needs to be designed for STRVCT

Also some articles to help us are delivered by Wallscope:

> The vocabularies are all RDF vocabularies in SKOS notation. To read more, check out either the official spec or some of our blog posts for more insight. This one is particularly useful to help introduce you to Linked Data & RDF, written by our very own @afduarte

## RDF
RDF stands for Resource Description Framework. It is a meta system officially a standard of W3C. The system uses a concept of 'triples'. A triple is a description of the relationship between an object and a subject.

```
Bart knows Jane. And Jane told Bart she went on a holiday to Spain. Therefore Bart knows that Spain and holidays exists.

```

The above example shows us the power of relational data.

## OWL

OWL is the Web Ontology Language. It is built upon the RDF framework. With OWL we are able to describe objects and give them relational data. The data is then used by the framework to link to other data.

## Linked Data
Linked data is something that's been here for a while. But a lot of companies don't really talk about it that they use this technology. Linked data is becoming more and more popular as more players get to know the full power.

Linked data is possible because it displays the knowledge in a organization. The relation between data creates new data. Thus with linked data being displayed in a knowledge graph. One gets to see the full knowledge within an organization. This makes organizing and researching much easier.

Described by W3C:

> The term LinkedData refers to a set of best practices for publishing structured data on the Web. These principles have been coined by Tim Berners-Lee in the design issue note LinkedData. The principles are:

> Use URIs as names for things
Use HTTP URIs so that people can look up those names.
When someone looks up a URI, provide useful information.
Include links to other URIs. so that they can discover more things.
The idea behind these principles is on the one hand side, to use standards for the representation and the access to data on the Web.
On the other hand, the principles propagate to set hyperlinks between data from different sources.

> These hyperlinks connect all LinkedData into a single global data graph, similar as the hyperlinks on the classic Web connect all HTML documents into a single global information space. Thus, LinkedData is to spreadsheets and databases what the Web of hypertext documents is to word processor files.
  

## STRVCT
STRVCT is the project Wallscope is working on. It is Johnny's personal project and together with his colleagues they aim to create a tool that can parse and display relational data. The project aims to create Structured Vocabulary, hens the name STRVCT. The tools uses data from the client and generated linked data out of it. The data is then being visualize on the front-end within a Vue.JS framework.

## STRVCT API
> The STRVCT Backend API is written in Kotlin. It serves as the bridge between the front-end (written in Vue.js with TypeScript/PUG/SCSS) and the triplestore (Blazegraph) which stores the generated vocabulary.

# Vocabulary

> The vocabularies are all RDF vocabularies in SKOS notation. To read more, check out either [the official spec](https://www.w3.org/TR/swbp-skos-core-spec/) or [some of our blog posts](https://medium.com/wallscope) for more insight. [This one](https://medium.com/wallscope/linked-data-a-conceptual-exploration-9860a1f44d68?source=collection_home---6------7-----------------------) is particularly useful to help introduce you to Linked Data & RDF, written by our very own [@afduarte](https://github.com/afduarte)

> There are many serialisations of RDF, the most human readable and the format that you are provided is `.ttl (Turtle)`. The examples in this section write out concepts in `.ttl` format. 

> In short, STRVCT will generate a vocabulary where each concept (think individual) will have a set amount of properties: a name, some note, some keywords, and a "parent" concept. One concept can have one & only one parent, but many children. 

Here's the general shape of a concept in a vocabulary: 

```
<conceptURI> a skos:Concept ;
schema:keywords "comma, separated, keywords" ;
skos:prefLabel "concept name" ;
skos:note "some note about the concept" ;
skos:broader <anotherConceptUri> .
```
> A concept is not limited in how many properties it can have (some in the examples provided have others such as skos:hiddenLabel). These are allowed. A concept can also have as few properties as it wants, provided it has a [URI](https://www.w3.org/wiki/URI) and a [name](https://www.w3.org/2012/09/odrl/semantic/draft/doco/skos_prefLabel.html).
It's easier to think of a vocabulary as a tree-like hierarchy. Here's the general shape a vocabulary takes:

```
a
	b (child of a)
		c (child of b)
d
	f (child of d)
e
```


# Vue JS


# Companies using Linked Data