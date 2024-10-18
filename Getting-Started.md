## What this library does for you


## Integrating into a project
A project should only ever contain one `DataManager` instance. The constructor takes the following params, in the following order: A unique id to the service instance (String), a `HikariConfig`, the host of a Redis server (String), the port of the Redis server (int). Note that the server id must be unique among the running services using the same Redis instance.

### Prerequisites
A `ThreadUtilProvider` must be set before working with the `DataManager`. Ensure to call `ThreadUtils.setProvider(ThreadUtilProvider)`.


### Messaging integration
The data library will not work with other services unless a messenger is set. After creating a new `DataManager` instance, be sure to call `DataMaganer#setMessenger(Messenger)` with a messenger.


After a `DataManager` is initialized, we can begin accessing data via a `DataProvider`. Each `DataProvider` is for a specific type of `UniqueData`. Note that when there are multiple levels of inheritance for a specific `UniqueData` object, only one provider should be used. When implementing a `DataProvider`, the constructor should do the following: register the provider, and load all data **synchronously**. An example of this is provided below:
```java
    public ProxyPlayerProvider() {
        StaticProxy.getInstance().getDataManager().registerDataProvider(this);
        loadAllSync(StaticProxy.getInstance().getDataManager());
    }
```

TODO: explain threadutils shutdown process
