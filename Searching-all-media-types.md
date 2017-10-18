This page explains how you can search the iTunes store for all media types in one call using [MediaSearch](https://etherealt.github.io/ItunesSearch/docs/com/tobiadeyinka/itunessearch/search/MediaSearch.html).

#### Basic search example
Here's how to search for a term in all media types and in every attribute of the items:
```java
new MediaSearch()
    .with("something")
    .execute();
```
This call returns a list of items of all types available in the iTunes store that have any attribute (title, genre, author etc.) that match your search term.

#### Searching a specific attribute