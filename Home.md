###Welcome to the fk-android-batching wiki!

BatchManager : It is the entry point to the library, where in the client will use the instance of the batch manager to push in data to the library for batching.

[**Batching Strategy**](https://github.com/Flipkart/fk-android-batchnetworking/wiki/Batching-Strategy) : It is an interface, wherein the BatchingStrategy must implement this interface and override all it's methods.

[**PersistenceStrategy**](https://github.com/Flipkart/fk-android-batchnetworking/wiki/Persistence-Strategy) : It is an interface, where all the persistence logic comes in. The library has 3 persistence strategies on its own, or the client can provide his/her own persistence layer to persist the events, just to make sure that there is no loss of events (in case of app crash)

[**OnBatchReadyListener**](https://github.com/Flipkart/fk-android-batchnetworking/wiki/OnBatchReadyListener) : It is a interface, which gives a callback, whenever the batch is ready. The client can consume the batch, and can make a network call to the server. There are various types of OnBatchReadyListener which will be discussed later.

[**Data**](https://github.com/Flipkart/fk-android-batchnetworking/wiki/Data) : It is an abstract class, wherein the client will need to extend this class for his events.

####See pages in the right for in-depth details of the library