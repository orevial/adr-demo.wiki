## Architecture

Our architecture looks like :

![](https://github.com/orevial/adr-demo/blob/master/doc/adr/0005-use-gcs-as-storage-backend/microservices-architecture-with-gcs.png)

**Schema explanations**

* Front service is responsible for the UI and for calling each of the microservices it needs
* Thumbnail service is responsible for generating thumbnail images of a given raw image
* Upload service takes a raw image as input and store it to the storage backend, then it indexes it to ES
* Search service takes a search query (simple or more complex) as an input and returns a list of images (possibly empty) that matched the query
* Download service takes an image id as an input and is responsible for returning the image itself to the user. Download service is also responsible for calling any needed conversion service (format, size, ...)
* Format converter and size converter services offer simple on-the-fly conversion of a given image

### Backends

#### Google Cloud Storage

GCS is used as our storage backends. We have a very simple use of GCS where we simply put raw images on GCS buckets. Note that we use a logical ordering for buckets that could allow us cleaning or other date-related operations in the (near ?) future. Paths could look like this:

`/images/year/month/day`

#### Elastic Search

ES is used as our search engine : it allows complex yet fast queries on multiple fields. Queries types include:
  * "and" queries to search on multiple tags
  * "or" queries to search on an exclusive list of tags
  * "startsWith" and "contains" search instead of current exact match searches
  * synonyms
