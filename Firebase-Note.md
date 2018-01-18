```javascript
const db = firebase.database();
let username_ref = db.ref().child('username');
username_ref.on('value', (snap) => {
  this.setState({
    username: snap.val()
  });
});
```

The `xx.on()` allow us to sync data in realtime. 