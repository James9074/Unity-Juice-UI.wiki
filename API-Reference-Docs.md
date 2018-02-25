Juice Docs
===

Note that _several_ args in these methods are optional. I'll update these docs later - this is more or less a quick view into what's in Juice currently. While all of these are great, to be honest I use `Juice.Instance.Delay()` the most, it's just so useful in so many places.

<div class="toc"><ul><li><a href="#ui" smoothhashscroll="">UI</a><ul><li><a href="#blink" smoothhashscroll="">Blink</a></li><li><a href="#fadegroup" smoothhashscroll="">FadeGroup</a></li><li><a href="#fadeinsprite" smoothhashscroll="">FadeInSprite</a></li><li><a href="#fadeoutsprite" smoothhashscroll="">FadeOutSprite</a></li><li><a href="#fadesprite" smoothhashscroll="">FadeSprite</a></li><li><a href="#fillimage" smoothhashscroll="">FillImage</a></li><li><a href="#lerpspritecolor" smoothhashscroll="">LerpSpriteColor</a></li><li><a href="#stretch" smoothhashscroll="">Stretch</a></li><li><a href="#tween" smoothhashscroll="">Tween</a></li><li><a href="#moveslider" smoothhashscroll="">MoveSlider</a></li><li><a href="#numbercounter" smoothhashscroll="">NumberCounter</a></li><li><a href="#pulsegroup" smoothhashscroll="">PulseGroup</a></li><li><a href="#resizelayoutelement" smoothhashscroll="">ResizeLayoutElement</a></li><li><a href="#rotate" smoothhashscroll="">Rotate</a></li></ul></li><li><a href="#utilities" smoothhashscroll="">Utilities</a><ul><li><a href="#delay" smoothhashscroll="">Delay</a></li><li><a href="#fadevolume" smoothhashscroll="">FadeVolume</a></li><li><a href="#lerpmaterialproptery" smoothhashscroll="">LerpMaterialProptery</a></li></ul></li><li><a href="#transforms" smoothhashscroll="">Transforms</a><ul><li><a href="#applyforce" smoothhashscroll="">ApplyForce</a></li><li><a href="#moveto" smoothhashscroll="">MoveTo</a></li><li><a href="#scale" smoothhashscroll="">Scale</a></li><li><a href="#spin" smoothhashscroll="">Spin</a></li></ul></li></ul></div>

# UI

## Blink

> _Usage: Blink(aGroup, aNumPulses, aTimeBetweenPulses, aTimeLitUp, aCallback)_

Blinks a CanvasGroup a number of times.

| Name | Description |
| ---- | ----------- |
| aGroup | *UnityEngine.CanvasGroup*<br>A CanvasGroup |
| aNumPulses | *System.Int32*<br>How many blinks to perform (-1 = infinite) |
| aTimeBetweenPulses | *System.Single*<br>How long to pause between blinks |
| aTimeLitUp | *System.Single*<br>How long to stay lit |
| aCallback | *System.Action*<br>What logic to execute after the last blink, if any |

## FadeGroup

> _Usage: FadeGroup(aGroup, aTime, aTarget, aScaledTime, aCallback)_

Fades a CanvasGroup to a target alpha.

| Name | Description |
| ---- | ----------- |
| aGroup | *UnityEngine.CanvasGroup*<br>The CanvasGroup |
| aTime | *System.Single*<br>The time it should take |
| aTarget | *System.Single*<br>The end alpha |
| aScaledTime | *System.Boolean*<br>Should this be scaled with Time.TimeScale? |
| aCallback | *System.Action*<br>Any logic to execute once the target state is reached |

## FadeInSprite

> _Usage: FadeInSprite(aSprite, aTime)_

Fades a Sprite in.

| Name | Description |
| ---- | ----------- |
| aSprite | *UnityEngine.SpriteRenderer*<br>The Sprite |
| aTime | *System.Single*<br>The time it should take |

## FadeOutSprite

> _Usage: FadeOutSprite(aSprite, aTime)_

Fades a Sprite out.

| Name | Description |
| ---- | ----------- |
| aSprite | *UnityEngine.SpriteRenderer*<br>The Sprite |
| aTime | *System.Single*<br>The time it should take |

## FadeSprite

> _Usage: FadeSprite(aSprite, aTime, aTarget)_

Fades a Sprite to a target alpha.

| Name | Description |
| ---- | ----------- |
| aSprite | *UnityEngine.SpriteRenderer*<br>The Sprite |
| aTime | *System.Single*<br>The time it should take |
| aTarget | *System.Single*<br>The end alpha |

## FillImage

> _Usage: FillImage(aImage, aTime, aTargetValue, aCurve, aCallback)_

Fills (or unfills) an image over time (think progress bars)

| Name | Description |
| ---- | ----------- |
| aImage | *UnityEngine.UI.Image*<br>An image to fill |
| aTime | *System.Single*<br>How long this should take |
| aTargetValue | *System.Single*<br>A target fill value |
| aCurve | *UnityEngine.AnimationCurve*<br>An AnimationCurve to fill on |
| aCallback | *System.Action*<br>What to do at the end, if anything |

## LerpSpriteColor

> _Usage: LerpSpriteColor(aSprite, aTime, aTarget, aScaledTime, aCallback)_

Lerps a sprite's color to a target color over time.

| Name | Description |
| ---- | ----------- |
| aSprite | *UnityEngine.SpriteRenderer*<br>The spriterenderer |
| aTime | *System.Single*<br>How long should this take? |
| aTarget | *UnityEngine.Color*<br>What color are we going to? |
| aScaledTime | *System.Boolean*<br>Should this be affected by scaled time? |
| aCallback | *System.Action*<br>Now what? |

## Stretch

> _Usage: Stretch(aRect, aTime, aSize, aCurve, aCallback)_

Stretch a RectTransform to a specified size over time

| Name | Description |
| ---- | ----------- |
| aRect | *UnityEngine.RectTransform*<br>The RectTransform to me stretched |
| aTime | *System.Single*<br>The time it should take to complete |
| aSize | *UnityEngine.Vector2*<br>A size: Vector2(width,height) |
| aCurve | *UnityEngine.AnimationCurve*<br>How should the animation look? |
| aCallback | *System.Action*<br>Should anything happen after we finish? |

## Tween

> _Usage: Tween(aRect, aTime, aDistance, aCurve, aCallback)_

Tween moves a RectTransform a certain distance in a certain time.

| Name | Description |
| ---- | ----------- |
| aRect | *UnityEngine.RectTransform*<br>The RectTransform to me moved |
| aTime | *System.Single*<br>The time it should take to complete |
| aDistance | *UnityEngine.Vector2*<br>A distance: Vector2(width,height) |
| aCurve | *UnityEngine.AnimationCurve*<br>How should the animation look? |
| aCallback | *System.Action*<br>Should anything happen after we finish? |

## MoveSlider

> _Usage: MoveSlider(aSlider, aTime, aTargetValue, aCurve, aCallback)_

Slides a Slider object to a specified value over X time

| Name | Description |
| ---- | ----------- |
| aSlider | *UnityEngine.UI.Slider*<br>The slider to move |
| aTime | *System.Single*<br>How long should this process take? |
| aTargetValue | *System.Single*<br>Where should the slider land? |
| aCurve | *UnityEngine.AnimationCurve*<br>What type of animation should we apply? |
| aCallback | *System.Action*<br>Anything to perform after it's all over (if anything) |

## NumberCounter

> _Usage: NumberCounter(aText, aStartingNumber, aModifierNumber, aTime, aScale, aScaledTime, aCallback)_

Quickly increase a Text element's number value

| Name | Description |
| ---- | ----------- |
| aText | *UnityEngine.UI.Text*<br>The text element |
| aStartingNumber | *System.Int32*<br>The starting number |
| aModifierNumber | *System.Int32*<br>The amount to increase or decrease aStartingNumber by |
| aTime | *System.Single*<br>How long should this take? |
| aScale | *UnityEngine.AnimationCurve*<br>Should we change the size over time? |
| aScaledTime | *System.Boolean*<br>Should this be affected by scaled time? |
| aCallback | *System.Action*<br>Now what? |

## PulseGroup

> _Usage: PulseGroup(aGroup, aRepeatTime, aLowAlpha, aHighAlpha, aUp, aTime)_

Pulses a CanvasGroup by fading it's alpha in and out

| Name | Description |
| ---- | ----------- |
| aGroup | *UnityEngine.CanvasGroup*<br>The CanvasGroup |
| aRepeatTime | *System.Single*<br>How long should one entire pulse take? |
| aLowAlpha | *System.Single*<br>How transparent is the group at it's lowest point? |
| aHighAlpha | *System.Single*<br>How transparent is the group at it's highest point? |
| aUp | *System.Boolean*<br>Set to true start the pulse on an "up" beat |
| aTime | *System.Single*<br>How long do we pulse for? (0 = infinity) |

## ResizeLayoutElement

> _Usage: ResizeLayoutElement(aElement, aSize, aTime, aCurve, aCallback)_

Currently used to resize a Unity UI LayoutElement Vertically.

| Name | Description |
| ---- | ----------- |
| aElement | *UnityEngine.UI.LayoutElement*<br>LayoutElement to resize |
| aSize | *System.Single*<br>How tall should it become? |
| aTime | *System.Single*<br>How long should it take? |
| aCurve | *UnityEngine.AnimationCurve*<br>How should it look? |
| aCallback | *System.Action*<br>What should happen after we're done, if anything? |

## Rotate

> _Usage: Rotate(aRect, aTime, aRotationAmount, aDirection, aCurve, aCallback)_

Rotates the object a number of degrees in a specified direction.

| Name | Description |
| ---- | ----------- |
| aRect | *UnityEngine.RectTransform*<br>The RectTransform to be rotated |
| aTime | *System.Single*<br>The time it should take to complete |
| aRotationAmount | *UnityEngine.Vector3*<br>In how many euler angles to rotate |
| aDirection | *System.Int32*<br>should we rotate positive or negative (i.e., right or left) |
| aCurve | *UnityEngine.AnimationCurve*<br>How should the animation look? |
| aCallback | *System.Action*<br>Should anything happen after we finish? |

# Utilities

## Delay

> _Usage: Delay(aTime, aCallback, aCaller)_

Delays a delegated action.

| Name | Description |
| ---- | ----------- |
| aTime | *System.Single*<br>How long to wait before executing the action |
| aCallback | *System.Action*<br>What logic to execute after the delay |
| aCaller | *UnityEngine.Object*<br>Pass in a caller to prevent the callback from invoking if the caller is destroyed during the delay |

## FadeVolume

> _Usage: FadeVolume(aSource, aTime, aVolume, aCurve, aCallback)_

Fades the volume on an AudioSource over time

| Name | Description |
| ---- | ----------- |
| aSource | *UnityEngine.AudioSource*<br>An AudioSource to fade |
| aTime | *System.Single*<br>How long the fade should take |
| aVolume | *System.Single*<br>A target volume |
| aCurve | *UnityEngine.AnimationCurve*<br>Optionally, an AnimationCurve to fade the volume through |
| aCallback | *System.Action*<br>What happens after we're finished fading, if anything? |

## LerpMaterialProptery

> _Usage: LerpMaterialProptery(aMaterial, aTime, aTarget, aPropertyType, aPropertyName, aTargetColor, aTargetValue, aScaledTime, aCallback)_

Lerps a material's color to a target color over time.

| Name | Description |
| ---- | ----------- |
| aMaterial | *UnityEngine.Material*<br>The material instance |
| aTime | *System.Single*<br>How long should this take? |
| aTarget | *Juice.MaterialPropertyType*<br>What color are we going to? |
| aPropertyType | *System.String*<br>What is the property's type? |
| aPropertyName | *UnityEngine.Color*<br>What is the property's name? |
| aTargetColor | *System.Single*<br>If it's a color, what color are we going to |
| aTargetValue | *System.Boolean*<br>If it's a float, what float are we going to |
| aScaledTime | *UnityEngine.AnimationCurve*<br>Should this be affected by scaled time? |
| aCallback | *System.Action*<br>Now what? |

# Transforms

## ApplyForce

> _Usage: ApplyForce(aTransform, aTime, aPos, aLocalPos, aCurve, aCallback)_

Moves a transform to any given position over a specified time, but respects other forces of movement, unlike MoveTo

| Name | Description |
| ---- | ----------- |
| aTransform | *UnityEngine.Transform*<br>The transform to move |
| aTime | *System.Single*<br>How long it should take to complete the move |
| aPos | *UnityEngine.Vector3*<br>A position to end up at, relative to the start pos |
| aLocalPos | *System.Boolean*<br>Should we use transform.localPosition? If false, this will use transform.position. |
| aCurve | *UnityEngine.AnimationCurve*<br>How should it look? |
| aCallback | *System.Action*<br>What should happen after we're done, if anything? |

## MoveTo

> _Usage: MoveTo(aTransform, aTime, aPos, aLocalPos, aCurve, aCallback)_

Moves a transform to any given position over a specified time

| Name | Description |
| ---- | ----------- |
| aTransform | *UnityEngine.Transform*<br>The transform to move |
| aTime | *System.Single*<br>How long it should take to complete the move |
| aPos | *UnityEngine.Vector3*<br>Where should we move this transform to? |
| aLocalPos | *System.Boolean*<br>Should we use transform.localPosition? If false, this will use transform.position. |
| aCurve | *UnityEngine.AnimationCurve*<br>How should it look? |
| aCallback | *System.Action*<br>What should happen after we're done, if anything? |

## Scale

> _Usage: Scale(aTransform, aScale, aTime, aCurve, aCallback)_

Scales the transform to it's current scale plus aScale

| Name | Description |
| ---- | ----------- |
| aTransform | *UnityEngine.Transform*<br>The transform to scale |
| aScale | *UnityEngine.Vector3*<br>How much should we scale this transform ("Ex new Vector3(1,1,1) will add to it's scale by 1) |
| aTime | *System.Single*<br>The time it takes to scale |
| aCurve | *UnityEngine.AnimationCurve*<br>A curve to follow |
| aCallback | *System.Action*<br>What to do at the end, if anything |

## Spin

> _Usage: Spin(aTransform, aTime, aSpeed, aAxis, aCurve, aScaledTime, aCallback)_

Spin a transform on any axis!

| Name | Description |
| ---- | ----------- |
| aTransform | *UnityEngine.Transform*<br>A transform to spin |
| aTime | *System.Single*<br>How long do we spin for? |
| aSpeed | *System.Single*<br>How fast should we spin? |
| aAxis | *UnityEngine.Vector3*<br>A vector3 axis to spin on |
| aCurve | *UnityEngine.AnimationCurve*<br>An animationCurve to spin on |
| aScaledTime | *System.Boolean*<br>Should this respect scaled time? |
| aCallback | *System.Action*<br>What to do at the end, if anything |
