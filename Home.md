# Documentation
This fork adds the functionality of animations for 
metrics of classes and methods to Getaviz.

## How to test it
Start the Getaviz UI with an AFrame model of your choice and 
use the **test\aframeMetricAnimation** setup.

example: http://localhost:8082/ui/index.php?setup=test/aframeMetricAnimation&model=City%20bank%20aframe&aframe=true

## How it works
A new widget for MetricAnimations was added to the Getaviz UI.
The widget comes in two different views: list-view and combobox-view.
The view and other parameters can be changed in the configuration.

## Configuration
 * **widgetUi**: Choose the view type of the widget
    * possible values: **list, combobox**
    * list-view allows to select multiple animations for one metric (hold Cmd)
    * combobox-view allows to see all active animations in the widget, but does not allow multiple animations per metric
 * **colorAnimationColors**: Array of colors that can be chosen for color animations
 * **minColorChangeFrequency**: Color changing frequency of the entities with the lowest metric value.
   The value is the duration in milliseconds that it takes to animate from one color to the next.
   The Animation Frequency Scales between min and max Frequency, dependent on the metric value.
 * **maxColorChangeFrequency**: Color changing frequency of the entities with the lowest metric value.                   
 * **minExpandingFrequency**: If expandingAnimationType=size, then all entities grow and shrink in this frequency.
   If expandingAnimationType=frequency, then this is the frequency of the entities with the lowest metric value.
   The value ist the duration in milliseconds that it takes to animate from current size to the target size.
 * **maxExpandingFrequency**: Only used if expandingAnimationType=frequency. 
   The value is the frequency of the entities with the lowest metric value.
 * **metricValueTransformation**: Transform the metric value to better differentiate values at the lower or upper bounds.
   To focus on low values, choose logarithmic or root transformation. To better differentiate high values, choose square transformation.
   Choose 'none' or any other value to linear scale the metric values.
    * possible values: **none**, **logarithmic**, **root**, **square** 
 * **expandingAnimationType**: Choose the type of the expanding animation.
    * possible values: **frequency**, **size**
    * Frequency animation lets all entities grow to *defaultExpandScale*. They grow and shrink in a frequency dependent on their metric value.
    * Size animation lets all entities grow and shrink to a size dependent on their metric value.
      The size scales between their current size and *maxExpandingScale*. The frequency of this animation is always *minExpandingFrequency*.   
 * **defaultExpandScale**: Extends all entities to this scale if expandAnimationType=frequency
 * **maxExpandingScale**: Extends the the entities with the highest metric value to maxScale, if expandAnimationType=size.