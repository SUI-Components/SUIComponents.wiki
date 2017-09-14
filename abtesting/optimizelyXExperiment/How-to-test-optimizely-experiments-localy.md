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
