# User Interface Gestures and Controls

The native map controls can show a toolbar with controls that the user can use to navigate the map. These controls are compass, zoom, tilt and location.

![User Interface Controls](Content/User_Interface_Controls.png)

Our map engine also supports multiple gestures to navigate, such as pan, rotate, tilt, and zoom.

In some scenarios, it may be desirable to enable / disable these controls and/or gestures.

## Examples

### Disable Zoom Controls and Gestures

**Android**

>``` java
> MapUserInterfaceOptions uiOptions = mMap.getUserInterfaceOptions();
> // disable zoom control
> uiOptions.setZoomControlsEnabled(false);
> // disable zoom gesture
> uiOptions.setZoomGesturesEnabled(false);
>```

**Swift**

>``` swift
> let uiOptions = self.mapView.userInterfaceOptions
> // disable zoom control
> uiOptions.isZoomButtonsVisible  = false
> // disable zoom gesture
> uiOptions.isZoomEnabled = false
>```

**Objective-C**

>``` objectivec
> MSMapUserInterfaceOptions *uiOptions = [self.mapView userInterfaceOptions];
> // disable zoom control
> [uiOptions setIsZoomControlVisible:NO]
> // disable zoom gesture
> [uiOptions setIsZoomEnabled:NO]
>```
