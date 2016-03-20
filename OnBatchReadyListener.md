**OnBatchReadyListener** is an interface, with a method `void onReady(BatchingStrategy<E, T> causingStrategy, T batch)` which gets called, whenever the batch is ready. It is a basic listener callback for the batch. 

There are many variants of OnBatchReadyListener in the library, which we will discuss one by one.

* **TagBatchReadyListener** : TagBatchReadyListener, which implements the OnBatchReadyListener of type TagBatch, has a hashmap to store the tag with its corresponding listener. Each tag will have its own listener, so whenever a particular tag batch is formed, its corresponding listener will get called, regardless of the other tags.

  * `public void addListenerForTag(Tag tag, OnBatchReadyListener<E, TagBatchingStrategy.TagBatch<E>> listener)` : Used to add the tag and its corresponding listener to the hashmap. 

  * `private OnBatchReadyListener<E, TagBatchingStrategy.TagBatch<E>> getListenerByTag(Tag tag)` : Used to get a listener for a particular tag.

  * **NOTE** : This type of listener is useful if TagBatchingStrategy is used.