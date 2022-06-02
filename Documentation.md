# The _MAD_ architecture
The interest of using this recommended _Architecture Components_ is:
* Separation of concerns, single responsibility
* Drive UI from data models
* Support offline mode

![Class Diagram](https://github.com/machadaCosta/Linxo/blob/master/app/src/main/linxo-class-diagram.png)

## Data layer
The _Data layer_ is in charge of data rules:

-> how app creates, stores, changes data

-> repository can have one to many data sources

It's composed of:
* **Repository**: business logic `FakeRepository`
* **Data Source**: remote (and local) `FakeRemoteDataSource`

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
* `Album` with _id_, _title_,  _userId_ as immutable attributes and _author_ as mutable attribute (because it's obtained asynchronously)
* `User` with _id_ and _name_ as immutable attributes
* `Photo`

The remote classes:
* `FakeAPIService`: an interface containing the requests to API
* `FakeRemoteDataSource`: an object, implementation of _Singleton pattern_ in _Kotlin_, declaring a _Retrofit_ service instance
* `FakeRepository`: a class that contains the list of album, obtained via the `FakeRemoteDataSource` object, parameter of the constructor. It also contains a hash map of author, with _userId_ as a key, to easily seed each album with author name.

### References
[developer.android.com: Guide to app architecture](https://developer.android.com/topic/architecture)

[ChillCODING/Blog](https://www.chillcoding.com/blog/)

## UI Layer

The _UI layer_ is in charge of displaying data.

It's composed of:
* **UI elements** like `Fragment` and `Activity`
* **UI State** holders like `ViewModel`

This project uses the following Architecture Components:
* _viewModel_ (to hold data)
* _liveData_ (to update data)
* _viewBinding_ (to inflate layout)
* _dataBinding_ (to handle click on item list, for example)
* _Navigation_ with _fragments_ (to switch between screens)
* _Compose_ (for the second screen)

### References
[developer.android.com: Advanced RecyclerView use cases](https://developer.android.com/courses/pathways/android-development-with-kotlin-10)

[developer.android.com: App navigation](https://developer.android.com/courses/pathways/android-development-with-kotlin-6)

[developer.android.com: Compose](https://developer.android.com/courses/pathways/compose#codelab-https://developer.android.com/codelabs/jetpack-compose-state)

[github.com/android: Architecture samples](https://github.com/android/architecture-samples)
