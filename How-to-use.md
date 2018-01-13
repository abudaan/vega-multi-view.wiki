Most Basic example:

```javascript
import { addViews } from 'vega-multi-view';

const config = {
    specs: {
        spec1: './specs/spec1.json',
        spec2: './specs/spec2.json',
    },
};

addViews(data)
    .then(result => console.log(result));
```
