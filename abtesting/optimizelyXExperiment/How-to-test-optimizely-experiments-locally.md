> How to test your experiments when they are not activated yet.

## Prerequisits

### Have access to Optimizely interface
If you don't have it yet, request an access to your project in https://app.optimizely.com/v2.


### Optimizely snippet must be loaded
If the snippet is not loaded by default in your local environment, your shall insert it manually in your project:

```html
<head>
  <script src="https://cdn.optimizely.com/js/{your-client-id}.js"></script>
  <!-- ... -->
</head>
```

## Steps

### Launch your project locally
You need to serve your project locally.

In this case, we'll assume the project is served at http://localhost:3000 and our experiment name is "My Experiment"

### Open your experiment edition page

* `Experiments` > `My Experiment` > `Variations`
* Click on `Edit` the desired variation to debug

![](.assets/opti-variations-screen.png)

### Open the preview

* Click on `Preview`

A new tab is created with a simulation of Optimizely displaying the choosen variation.

As you can see, it's the URL of your page plus a query string like this.

```
https://my-domain.com/my-page
  ?optimizely_token={big hash}
  &optimizely_x={number}
  &optimizely_x_audiences=
  &optimizely_preview_layer_ids={number}
  &optimizely_snippet={number}
  &optimizely_preview_mode_CAMPAIGN={number}
```

**These params are parsed by OptimizelyX SDK and make it emulate the behavior of your experiment.**

### Modify the URL

To do the simulation on you local environment, you need to replace the production url but its local correspondance:

```
http://localhost:3000/my-page
  ?optimizely_token={big hash}
  &optimizely_x={number}
  &optimizely_x_audiences=
  &optimizely_preview_layer_ids={number}
  &optimizely_snippet={number}
  &optimizely_preview_mode_CAMPAIGN={number}
```

### Check the info

If the preview works, an Optimizely helper will be added to your page:

![](.assets/opti-helper-collapsed.png)

Click on it to display all the info related to the current simulation:

![](.assets/opti-helper-open.png)

> If you open the JS console, you'll find a stack of usefull logs to see what's Optimizely doing internally.

## Debugging

To debug the state of your experiments, you can log it in the console:

```js
optimizely.get('state').getExperimentStates()
```

It will return an object with experiments referenced by their id:

```

{
  "8744731652": {
    "audiences": [],
    "variation": {
      "id": "8735263606",
      "name": "Original"
    },
    "visitorRedirected": false,
    "isActive": true,
    "id": "8744731652",
    "experimentName": "[TM] Save search button in list",
    "isInExperimentHoldback": true
  },
  "8741811586": {
    "audiences": [],
    "variation": {
      "id": "8735161426",
      "name": "Original"
    },
    "visitorRedirected": false,
    "isActive": true,
    "id": "8741811586",
    "experimentName": "New search Map",
    "isInExperimentHoldback": false
  }
}
```

Each object contains all info about the experiment state for the current user.

> The variation will be desplayed to user only if both `isActive` and `isInExperimentHoldback` equal `true`.
> Even if `isActive` and `variation` have a value, **if `isInExperimentHoldback` equals `false` it means that the experiment is not active for the current user**.

> This last can also be used to debug in production environments