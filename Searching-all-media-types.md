This page explains how you can search the iTunes store for all media types in one call using [MediaSearch](https://etherealt.github.io/ItunesSearch/docs/com/tobiadeyinka/itunessearch/search/MediaSearch.html).

#### Basic search example
Here's how to search for a term in all media types and in every attribute of the items:
```java
new MediaSearch()
    .with("something")
    .execute();
```
