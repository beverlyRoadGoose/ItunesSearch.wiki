This page explains how you can search the iTunes store for all media types in one call using _[MediaSearch](https://etherealt.github.io/ItunesSearch/docs/com/tobiadeyinka/itunessearch/search/MediaSearch.html)_.

#### Basic search example
Here's how to search for a term in all media types and in every attribute of the items:
```java
new MediaSearch()
    .with("something")
    .execute();
```
This call returns a list of items of all types available in the iTunes store that have any attribute (title, genre, author etc.) that match your search term.

#### Searching a specific attribute
To specify the attribute you want to compare your search term with for example getting items of a genre, just specify the attribute using _[inAttribute()](https://etherealt.github.io/ItunesSearch/docs/com/tobiadeyinka/itunessearch/search/MediaSearch.html#inAttribute-com.tobiadeyinka.itunessearch.media.enums.MediaAttribute-)_:
```java
new MediaSearch()
    .with("something")
    .inAttribute(MediaAttribute.GENRE)
    .execute();
```
You can view a list of all the attributes [here](https://etherealt.github.io/ItunesSearch/docs/com/tobiadeyinka/itunessearch/media/enums/MediaAttribute.html) and more details can be found on the [iTunes API documentation](https://affiliate.itunes.apple.com/resources/documentation/itunes-store-web-service-search-api/#searching)