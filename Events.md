## Events in Git Labels
Git Labels uses an event driven approach for the interactions and sharing of data among the different components to reduce coupling. It primarily uses **PubSubJS** - <https://github.com/mroderick/PubSubJS> for handling its events. Below are some code examples that demonstrate how to use PubSubJS to publish and subscribe to events:

### Publishing events asynchronously
```javascript
PubSub.publish("group-label/unselect-item", {itemID: itemID} );
```

### Publishing events synchronously
```javascript
PubSub.publishSync("group-label/unselect-item", {itemID: itemID} );
```

### Subscribing to events
```javascript
PubSub.subscribe("side-bar-ui/update-data", this.handleDestroyedEvent.bind(this) );
```

### Learn more
To learn more about **PubSubJS**, you can visit <https://github.com/mroderick/PubSubJS>