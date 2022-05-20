# The _MAD_ architecture
The interest of using this recommended _Architecture Components_ is:
* Separation of concerns, single responsibility
* Drive UI from data models
* Support offline mode

## Data layer
The _Data layer_ is composed of 2 parts:
* **Repository**: business logic `FakeRepository`
* **Data Source**: remote (and local) `FakeRemoteDataSource`

It's in charge of data rules.

-> how app creates, stores, changes data

-> repository can have one to many data sources

### API endpoints
* albums: [https://jsonplaceholder.typicode.com/albums](https://jsonplaceholder.typicode.com/albums)
* users: [https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)
* photos: [https://jsonplaceholder.typicode.com/photos](https://jsonplaceholder.typicode.com/photos)

### JSON objects

 album:
* id
* title
* userId

user:
* id
* name

photo:
* albumId
* thumbnailUrl

### Main classes
The _data_ classes:
* `Album`
* `User`
* `Photo`

The remote classes:
* `FakeAPIService`: an interface containing the requests to API
* `FakeRemoteDataSource`: an object, implementation of _Singleton pattern_ in _Kotlin_, declaring a _Retrofit_ service instance

### References
[developer.android.com: Guide to app architecture](https://developer.android.com/topic/architecture)

[ChillCODING/Blog](https://www.chillcoding.com/blog/)

