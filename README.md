# jobqueue

<a href="https://central.sonatype.com/artifact/org.kasync/jobqueue">![Maven Central Version](https://img.shields.io/maven-central/v/org.kasync/jobqueue)</a>

**jobqueue** is a concurrency management library for Kotlin.

## PartitionedJobQueue

The `PartitionedJobQueue` can be used to group coroutines based on an arbitrary key, and ensure coroutines in the same group can never run concurrently.

A `PartitionedJobQueue` requires a `coroutineContext`:

```kotlin
val partitionedJobQueue = PartitionedJobQueue(
    coroutineContext = coroutineContext,
    channelCount = 10
)
```

Jobs can be executed using the `submit` function:

```kotlin
jobQueue.submit(key = "user_123") {
    firstJob()
}

jobQueue.submit(key = "user_123") {
    secondJob()
}
```

Because these two jobs have been submitted with the same key, they will not run concurrently. The second job (`secondJob`) will be run after the first one (`firstJob`) completes.

On the other hand, if a job is submitted with a different key (e.g. `user_456`), it will be allowed to run concurrently with these two jobs.

## PartitionedConsumer

The `PartitionedConsumer` can be used to subscribe to a `Flow<T>` stream and partition the processing of the values based on a user-defined partition key.

A `PartitionedConsumer` can be created using `createConsumer`. The `createConsumer` required an acknowledgement function to be passed in.

```kotlin
fun acknowledge(value: Message, throwable: Throwable?) {
    if (throwable == null) {
        // the value was processed successfully
    } else {
        // An exception was thrown during the processing of the value
    }
}

val consumer = createConsumer<Message>(
    channelCount = 5,
    inputQueueCapacity = 3,
    ack = ::acknowledge
)
```

- `channelCount` represents how many different partitions the `PartitionedConsumer` should use.
- `inputQueueCapacity` represents how many 

## License

Copyright 2023 Flavien Charlon

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and limitations under the License.
