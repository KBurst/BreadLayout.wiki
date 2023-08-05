## Source Code Description ##

##### F:BreadLayout.BreadLayout._currentX

 Value representing the current X translation of the content.



---
##### F:BreadLayout.BreadLayout._currentY

 Value representing the current Y translation of the content.



---
##### F:BreadLayout.BreadLayout._offsetX

 Value used to help align the X translation of the content.



---
##### F:BreadLayout.BreadLayout._offsetY

 Value used to help align the Y translation of the content.



---
##### F:BreadLayout.BreadLayout._widthBound

 Maximum value the content is allowed to be translated on the X axis.



---
##### F:BreadLayout.BreadLayout._heightBound

 Maximum value the content is allowed to be translated on the Y axis.



---
##### F:BreadLayout.BreadLayout._isContentPanning

 Flag to determine if the content is currently being panned.



---
##### F:BreadLayout.BreadLayout.ScaleFactor

 Factor used to adjust the zooming rate of the pinch gesture.



---
##### F:BreadLayout.BreadLayout.XBoundLimit

 Allowable margin for Left and Right translations before EventHandlers are invoked.



---
##### F:BreadLayout.BreadLayout.YBoundLimit

 Allowable margin for Up and Down translations before EventHandlers are invoked.



---
##### P:BreadLayout.BreadLayout.ItemsCollection

 Item Collection containing the BreadLayout. NOTE: This is used to allow the BreadLayout to complement the CarouselView, but isn't necessary for utilization.



---
##### E:BreadLayout.BreadLayout.RightShifted

 Event to be executed when the content is shifted to the right past the X Bound Limit.



---
##### E:BreadLayout.BreadLayout.LeftShifted

 Event to be executed when the content is shifted to the left past the X Bound Limit.



---
##### E:BreadLayout.BreadLayout.UpShifted

 Event to be executed when the content is shifted up past the Y Bound Limit.



---
##### E:BreadLayout.BreadLayout.DownShifted

 Event to be executed when the content is shifted down past the Y Bound Limit.



---
##### M:BreadLayout.BreadLayout.#ctor

 Layout that allows the user to Pan and Zoom its content.



---
##### M:BreadLayout.BreadLayout.ResetLayout

 Resets both the scale of the layout and sets its translation values back to the center.



---
##### M:BreadLayout.BreadLayout.ResetTranslations

 Resets the current translation values and sets the layout back to the center.



---
##### M:BreadLayout.BreadLayout.UpdateScale(Xamarin.Forms.PinchGestureUpdatedEventArgs)

 Changes the layout scale while updating the layout bounds.

|Name | Description |
|-----|------|
|pinchEventArgs: |Arguments containing the Pinch Scale and other attributes|


---
##### M:BreadLayout.BreadLayout.PinchUpdated(System.Object,Xamarin.Forms.PinchGestureUpdatedEventArgs)

 Updates the scale of the content during pinch status. Will also rebound the layout within its bounds after pinch.

|Name | Description |
|-----|------|
|sender: |View responsible for triggering this event|
|Name | Description |
|-----|------|
|pinchEventArgs: |Arguments containing the Pinch Scale and other attributes|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: Error to display during an unexpected gesture status



---
##### M:BreadLayout.BreadLayout.PanUpdated(System.Object,Xamarin.Forms.PanUpdatedEventArgs)

 Drags the layout around the screen to allow the user to view different portions of the layout. Accomplished by dynamically adjusting the translation values of the layout.

|Name | Description |
|-----|------|
|sender: |View responsible for triggering this event|
|Name | Description |
|-----|------|
|panEventArgs: |Arguments containing attributes pertaining to Swipes and Drags|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: Error to display during an unexpected gesture status



---
##### M:BreadLayout.BreadLayout.PanContent(Xamarin.Forms.PanUpdatedEventArgs)

 Changes the translation values of the content according to the Pan Event Arguments.

|Name | Description |
|-----|------|
|panEventArgs: |Arguments containing attributes pertaining to Swipes and Drags|


---
##### M:BreadLayout.BreadLayout.CompletePanGesture(System.Object,Xamarin.Forms.PanUpdatedEventArgs)

 Completes the Pan Gesture by executing the directional shift method (if applicable) as well as returning the layout back in bounds.

|Name | Description |
|-----|------|
|sender: |View responsible for triggering this event|
|Name | Description |
|-----|------|
|panEventArgs: |Arguments containing attributes pertaining to Swipes and Drags|


---
##### M:BreadLayout.BreadLayout.SetOffsets(Xamarin.Forms.PanUpdatedEventArgs)

 Changes the offset values according to the Pan Event Arguments.

|Name | Description |
|-----|------|
|panEventArgs: |Arguments containing attributes pertaining to Swipes and Drags|


---
##### M:BreadLayout.BreadLayout.SetBounds

 Adjusts the boundaries of the layout according to the Content.Scale.



---
##### M:BreadLayout.BreadLayout.ResetBounds

 Resets the boundaries of the layout.



---
##### M:BreadLayout.BreadLayout.ResetOffsets

 Resets the offset values of the layout.



---
##### M:BreadLayout.BreadLayout.ExecuteShiftMethod(System.Object,Xamarin.Forms.PanUpdatedEventArgs)

 Invokes the shift method according to the shift direction of the layout.

|Name | Description |
|-----|------|
|sender: |View responsible for triggering this event|
|Name | Description |
|-----|------|
|panEventArgs: |Arguments containing attributes pertaining to Swipes and Drags|


---
##### M:BreadLayout.BreadLayout.BounceLayout

 Moves the layout back to the boundary points.



---