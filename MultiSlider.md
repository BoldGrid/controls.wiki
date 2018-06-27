# Configuration

## Defaults
The MultiSlider control allows you to specify initial values for any control present in the UI. The base configuration defaults can be found in the multi-slider module within config.js. If your using preconfigured MultiSlider like margin or box shadow. You can find the config file within the corresponding module. Defaults can be found under the controlOptions.defaults structure. 

### Media

`[
   {
     media: [ 'base', 'phone', 'tablet', 'desktop', 'large' ],
     unit: 'px',
     isLinked: false,
     type: '',
     color: '#cecece',
     values: {
       'horizontal-position': 0,
       'vertical-position': 0,
       'blur-radius': 0,
       'spread-radius': 0
     }
   }
]`