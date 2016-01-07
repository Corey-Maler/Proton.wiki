Blueprint extensions developing.

All extensions -- JS function. They was initializing by code:
```
const Extension = require('_ext/<extension_name>');

const ElementExtension = new Extension()
```

Required fields: 
```
 ext.inputs = [] // inputs
 ext.outputs = [] // outputs
 ext.html = DOMObject; // HTML
```
Other fields don't used.

Output format: 
```
  title: 'string',
  size: 'size', 
  emit(val) {
    /// message handler
  }
```

Input format:
```
const EventEmitter = require('events');
const Input = new EventEmitter();

Input.title // title
Input.size // size

To send message: Input.emit('message', val);
```