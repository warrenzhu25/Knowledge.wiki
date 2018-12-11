### Questions
1. Is producer thread-safe? If so, how to achieve thread safety?
2. What's the implementation difference for sync and async send?
3. If for each record one network call is triggered, the performance might be bad. How to improve performance?

### Send Steps
1. `ProducerInterceptors` to process record before send and after ack.
2. Wait on cluster metadata fetching `waitOnMetadata()`
3. Serialize key and value
4. Use `Partitioner` to calculate partition
5. Append record into `RecordAccumulator`
6. Wake up `Sender` thread if batch is full or new batch created
7. Return record append result future.



