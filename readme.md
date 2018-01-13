
## More examples

Let's look at some more examples:

### Example #1

```javascript
import { addViews } from 'vega-multi-view';
import spec1 from '../specs/vega-spec1';

spec1.vmvConfig = {
    leaflet: true,
    publish: [{
        signal: 'hover',
        as: 'spec1_hover',
    }],
    subscribe: [{
        signal: 'spec2_hover',
        as: 'hover',
    }],
};

const config = {
    specs: {
        spec1: spec1,
        spec2: ['../specs/spec2.yaml', {
            element: 'divSpec2',
            hover: true,
            publish: [{
                signal: 'hover',
                as: 'spec2_hover',
            }],
            subscribe: [{
                signal: 'spec1_hover',
                as: 'hover',
            }],
        }]
    }
};

addViews(data)
    .then(result => {
        const view1 = result.spec1.view;
        view1.hover();
    });

```
What we see here is two specs that respond to each other's hover signal.

The spec is imported as javascript object, then a configuration is added to the spec. You can safely add a `vmvConfig` entry to a spec because it will be stripped off before the spec is passed to the Vega parser. If you have to load a spec from the server it saves you a HTTP request if you inline the view specific configuration in the spec.

The second spec is added as a tuple; the first element is always the spec, the second the configuration. Remember that both spec and configuration can created from a:

* javascript object (POJO)
* JSON string
* uri of a JSON, BSON, CSON or YAML file.

Personally I find a Vega specs in YAML format the best readable. Also a YAML file is a bit smaller in file size compared to JSON.

In the resolve function of the `addViews` promise we have to enable hover event processing for spec1 because `hover` defaults to false and it hasn't been overridden in the view specific configuration. The configuration of spec2 has already overridden the global `hover` setting.

The [`vega-specs` project](https://github.com/abudaan/vega-specs) shows how you can create Vega specs in javascript and export them in several formats (JSON, BSON, CSON, YAML or as a template).

### Example #2

```javascript
import { addViews } from 'vega-multi-view';
import fetchYAML from 'fetch-helpers';

fetchYAML('../my-global-config.yaml', 'yaml')
    .then(data => addViews(data, 'yaml'))
    .then(result => {
        console.log(result)
    });

```
Here we see an example where the global configuration is loaded as a YAML file. We use a small library called `fetch-helpers` that can fetch files in JSON, BSON, CSON and YAML format and parses the content of the file to a javascript object.

Although both `fetch-helpers` and `vega-multi-view` detect the file-type automatically, you can optionally pass the type as argument which makes it a tiny bit faster.

Note that you can not provide a type for view specific configurations or for the vega specs; in those cases `vega-multi-view` will detect it for you and log a warning to the browser console if the type can not be inferred.

### Example #3

```javascript
import { addViews } from 'vega-multi-view';

addViews({
    specs: {
        spec1: '../specs/spec1.yaml'
    }
})
.then(result => {
    const view = result.spec1.view;
    view.addEventListener('mousedown', () => {
        addViews({
            specs: {
                spec2: '../specs/spec2.yaml'
            }
        });
    });
});
```
This example shows that you can call `addViews` repeatedly. Every spec must have a unique id so if you add another spec with id `spec1` in the example above, an error will be thrown. However you can overwrite existing specs if you set `overwrite` to `true` in the global settings.

### Example #4

```javascript
import { addViews, remove } from 'vega-multi-view';

addViews({
    specs: {
        spec1: '../specs/spec1.yaml'
    }
})
.then(result => {
    console.log(result) // { spec1: view...}
    setTimeout(() => {
        const result2 = removeViews('spec1');
        console.log(result2) // {}
    }, 3000);
});
```
This example shows how you can remove a view. The `removeViews` function takes a single id, a list of ids or an array of ids and returns the updated key-value store object. In this example the store is an empty object after we have removed the only view with id `spec`. Note that unlike `addViews` the `removeViews` function does not return a promise.

### Example #5

```javascript
import { addViews, removeViews } from '../../src/js/index';

const globalStylingCss = `
    html,
    body {
        color: white;
        background-color: #333;
        padding: 0;
        margin: 0;
    }

    .view {
        padding: 20px;
    }`
;

const spec4StylingCss = `
    .mark-path>path {
        fill: #C4FFC9 !important;
        fill-opacity: 0.3 !important;
        stroke-width: 0.1 !important;
    }

    .mark-path>path:hover {
        fill: #EEEA00 !important;
        fill-opacity: 1 !important;
        stroke-width: 5 !important;
        stroke: #00ffff !important;
    }`
;

const data = {
    styling: {
        css: globalStylingCss,
        addToHead: true,
        overwrite: false,
    },
    specs: {
        spec1: ['./specs/spec4.json', {
            element: 'map',
            leaflet: false,
            renderer: 'svg',
            styling: {
                css: spec4StylingCss,
                cssAppend: true,
                addToHead: true,
                classes: 'view',
            },
        }],
    },
    debug: true,
};

addViews(data)
    .then((result) => {
        console.log(result);
    });


```
This is an example of how you can add styling (only when using the SVG renderer). Note that we have to add `!important` to overrule the inline styling that the Vega renderer applies to the SVG elements. We set `cssAppend` to `true` to add the new styling rules to the existing ones.

## Add it to your own project

### Javascript

`vega-multi-view` is available both as esnext and commonjs module, and as UMD bundle.

#### Install for use as esnext or commonjs module

You can install `vega-multi-view` with npm or yarn:
```sh
# yarn
yarn add vega-multi-view

# npm
npm install --save vega-multi-view
```

#### Esnext (recommended)

Import the module to your javascript code:

```javascript
import { addViews, removeView } from 'vega-multi-view';
```

#### Commonjs

Import the module to your javascript code:

```javascript
const { addViews, removeView } =  require('vega-multi-view');
```

#### Coding like it's 1999

You can also add `vega-multi-view` as UMD bundle to your HTML page:

```html
<script src="https://cdn.rawgit.com/abudaan/vega-multi-view/v1.1.5/build/vmv.min.js"></script>
```

Then in your plain es5 javascript code:

```javascript
// vega-multi-view is available via the global variable vmv
var addViews = window.vmv.addViews;

addViews({
    specs: {
        spec1: ['../specs/spec4.json', {
            element: 'container',
            leaflet: true
        }]
    },
    debug: true
}).then(function (result) {
    console.log(result);
}).catch(function (error) {
    console.error(error);
});
```

The module has a poly-fill for Promise so `then` and `catch` are supported in older browsers as well. The module is hosted on [rawgit](https://rawgit.com/) which is a CDN that caches files from Github and serves them with the correct MIME type. Note that rawgit does not guarantee 100% uptime. If your application requires 100% uptime you can download the javascript and css file (see below) and host it from another server.

### CSS

Both Leaflet and Vega-tooltip provide their own stylesheet and unless your project already includes Leaflet and/or Vega-tooltip you have to add them to your project. Best is to bundle them with the other stylesheets of your project. You can import the files in the main stylesheet of your project from the `node_modules` folder:

```sass
/* sass */
@import ./node_modules/leaflet/dist/leaflet
@import ./node_modules/vega-tooltip/build/vega-tooltip.min
```
```less
/* less */
@import './node_modules/leaflet/dist/leaflet'
@import './node_modules/vega-tooltip/build/vega-tooltip.min'
```

Note that you do not accidentally add the `.css` extension otherwise the css compiler will just add a css @import statement which triggers an extra HTTP request.

You can also add the pre-compiled stylesheet to your HTML page:

```html
<link rel="stylesheet" type="text/css" href="https://cdn.rawgit.com/abudaan/vega-multi-view/v1.1.5/build/vmv.css" />
```

## See it in action

I made a related project called [vega-multi-view-server](https://github.com/abudaan/vega-multi-view-server) which is a simple REST API server that has a single endpoint that returns a global configuration object based on the spec ids you send to the server.

The server returns an HTML page with the rendered Vega views or a JSON string that you can process further to your liking. Here some examples:

1) <http://app4.bigdator.nl/6a/6b/4b/8a/8b> &rarr; returns a rendered Twig template
2) <http://app4.bigdator.nl/rest/4a/4b> &rarr; returns configuration object as JSON string
3) <http://app4.bigdator.nl/rest/simple.html> &rarr; loads configuration via API call and renders the views


### Example with REST API call

Below the HTML that uses the UMD approach and loads the global configuration file via a REST API call.

```html
<!doctype html>
<html>

<head>
    <title>vega</title>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <meta name="viewport" content="width=device-width, user-scalable=no, minimum-scale=1.0, maximum-scale=1.0">
    <link rel="stylesheet" type="text/css" href="https://cdn.rawgit.com/abudaan/vega-multi-view/v1.1.5/build/vmv.css" />
    <script src="https://cdn.rawgit.com/abudaan/vega-multi-view/v1.1.5/build/vmv.min.js"></script>
</head>

<body>
    <div id="container"></div>
    <script>
        // vega-multi-view is available via the global variable vmv
        var addViews = window.vmv.addViews;

        // feed the endpoint '/json' the parameters '6a' and '6b'
        var restApiUrl = '/json/6a/6b';

        // parse the global configuration and render the views
        addViews(restApiUrl)
            .then(function (result) {
                console.log(result);
            }).catch(function (error) {
                console.error(error);
            });
    </script>
</body>

</html>
```
