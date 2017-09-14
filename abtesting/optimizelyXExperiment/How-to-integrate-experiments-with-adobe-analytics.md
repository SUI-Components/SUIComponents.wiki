> How to make optimizely send events to Adobe Analytics

## Why ?

Usually Optimizely is a standalone tool the provides rich conversion reports.
But it require sending custom events to Optimizely, like here:

```js
window.optimizely.push({
  type: 'event',
  eventName: 'MyCustomEvent'
})
```

Nevertheless, it's possible to avoid this steps and analyze the results in our Adobe Analytics interface.


## Steps

### Activate Site Catalyst

To make Optimizely send events to Adobe, you need to activate the site catalyst with this snippet:

```js
window.optimizely.push([
  'activateSiteCatalyst',
  {"sVariable": myAdobeAnalyticsInstance]}
]);
```

`myAdobeAnalyticsInstance` is the object onto set adobe vars and props. Depending on your implementation it can vary.

For instance, integrating Adobe Analytics via Tealium, the snippet could be:

```js
window.optimizely = window.optimizely || [];
if(window.s_c_il && window.s_c_il[0]) {
  window.optimizely.push([
    'activateSiteCatalyst',
    {"sVariable": window.s_c_il[0]}
  ]);
} else {
  throw new Error("Adobe Analytics not found for integration with Optimizely X");
}
```

#### Where to add the snippet

The snippet can be added directly to your project, but a good practice is to add it as part as the Optmizely snippet.

##### Add it to *all* experiments

* `Project` > `Settings` > `Javascript`
* Paste the SiteCatalyst snippet in the text area
* Click on `Save`

> This is the recommended way

##### Add it to a *specific* experiment

* `Project` > `Experiments` > `My Experiment` >`Shared Code`
* Paste the SiteCatalyst snippet in the text area
* Click on `Save`

> In this case, you will have to redo the steps for any experiment you want to connect to Adobe.


### Define the variables

Optmizely will send to adobe both `Conversion Variable` and a `Traffic Variable`.

* `Project` > `Experiments` > `My Experiment` >`Integrations`

![](.assets/opti-integration-adobe.png)

* Choose the variable names

> The variables names must be provided by the Adobe Analytics account holder (usually the Product Owner).

### Check the info

#### Check Site Catalyst activation

* Activate the [Optimizely log](https://help.optimizely.com/QA_Campaigns_and_Experiments/Read_the_Optimizely_X_log
)
* Open the console
* Check the following log was output:

```
Optly / API / Executing: "activateSiteCatalyst " with arguments: {sVariable: AppMeasurement}
```

#### Check the variables

To check that the variables are correctly set, you can use the [Adobe Analytics Debugger](https://marketing.adobe.com/resources/help/en_US/sc/implement/debugger_install.html) to browse the variables.
