Sometimes you may get this exception:

> ____Caused by: Persistence already in use (32200)____
> ____at org.eclipse.paho.client.mqttv3.persist.MqttDefaultFilePersistence.open(MqttDefaultFilePersistence.java:108) [mqtt-client-0.4.0.jar:]____

This is because , you are trying to publish and subscrive to mq using the same client id, If you change the client id, it will solve this problem.

Please refer the following explanation:

> Looks like both clients are trying to use the same file for persistence.
> Javadocs for MqttDefaultFilePersistence.open() says

>     Initialise the persistent store. If a persistent store exists for this client ID then open it, otherwise create a new one. If the persistent store is already open then just return. An application may use the same client ID to connect to many different servers, so the client ID in conjunction with the connection will uniquely identify the persistence store required.
>     Throws: MqttPersistenceException - if there was a problem opening the persistent store.

> I suppose the file is already open, you must use a different clientId in your code for each one of your Mqtt clients.


