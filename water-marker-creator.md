Simple module to create water marker

1. Stand alone version

```html
<script src="path/to/watermarker-standalone.js"></script>
```
```javascript
document.addEventListener('DOMContentLoaded', function() {
  createMarker();
});
```
2. Module version

```javascript
import watermarker from 'watermarker-icx';

componentDidMount() {
  watermarker();
}
```
