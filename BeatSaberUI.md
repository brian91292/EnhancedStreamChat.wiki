## BeatSaberUI.AddHintText
```cs
public static HoverHint AddHintText(RectTransform parent, string text);
```
### Description
Creates a HoverHint component which can be used to display alt text when hovering over a UI element

### Parameters
| Parameter        | Description                                                                |
|------------------|----------------------------------------------------------------------------|
| parent           | The RectTransform of the UI component you want to parent the HoverHint to. |
| text             | The text to be displayed when hovering over the parent component.          |

### Returns
A reference to the newly created HoverHint component

&nbsp;
&nbsp;
&nbsp;

## BeatSaberUI.CreateUIButton
```cs
public static Button CreateUIButton(RectTransform parent, string buttonTemplate, UnityAction onClick = null, string buttonText = "BUTTON", Sprite icon = null);
public static Button CreateUIButton(RectTransform parent, string buttonTemplate, Vector2 anchoredPosition, UnityAction onClick = null, string buttonText = "BUTTON", Sprite icon = null);
public static Button CreateUIButton(RectTransform parent, string buttonTemplate Vector2 anchoredPosition, Vector2 sizeDelta, UnityAction onClick = null, string buttonText = "BUTTON", Sprite icon = null);
```
### Description
Creates a copy of a Unity Button component by name. 

### Parameters
| Parameter            | Description                                                             |
|----------------------|-------------------------------------------------------------------------|
| **parent**           | The RectTransform of the UI component you want to parent the button to. |
| **buttonTemplate**   | The name of the button to instantiate a copy of.                        |
| **anchoredPosition** | The position to anchor the newly created button.                        |
| **sizeDelta**        | The size of the newly created button.                                   |
| **onClick**          | Optional, the function to call when the button is clicked.              |
| **buttonText**       | Optional, this is the text that will be displayed on the button.        |
| **icon**             | Optional, an icon that will be displayed on the button.                 |

### Returns
A reference to the newly created Unity Button component

&nbsp;
&nbsp;
&nbsp;

## BeatSaberUI.CreateBackButton
```cs
public static Button CreateBackButton(RectTransform parent, UnityAction onClick = null);
```
### Description
Creates a button with a back icon on it

### Parameters
| Parameter   | Description                                                             |
|-------------|-------------------------------------------------------------------------|
| **parent**  | The RectTransform of the UI component you want to parent the button to. |
| **onClick** | Optional, the function to call when the button is clicked.              |

### Returns
A reference to the newly created Unity Button component

&nbsp;
&nbsp;
&nbsp;

## BeatSaberUI.CreateViewController
```cs
public static T CreateViewController<T>() where T : VRUIViewController
```
### Description
Instantiates a ViewController derived from VRUIViewController

### Returns
A reference to the newly created ViewController, type T

&nbsp;
&nbsp;
&nbsp;

## BeatSaberUI.CreateCustomMenu
```cs
public static T CreateCustomMenu<T>(string title) where T: CustomMenu
```
### Description
Instantiates a custom menu panel derived CustomMenu

### Parameters
| Parameter | Description                                                |
|-----------|------------------------------------------------------------|
| **title** | The menu name to be displayed above the custom menu panel. |

### Returns
A reference to the newly created CustomMenu, type T

&nbsp;
&nbsp;
&nbsp;

## BeatSaberUI.CreateLoadingSpinner
```cs
public static GameObject CreateLoadingSpinner(Transform parent);
```
### Description
Instantiates a spinning loading icon

### Parameters
| Parameter  | Description                                                                  |
|------------|------------------------------------------------------------------------------|
| **parent** | The transform of the UI component you want to parent the loading spinner to. |

### Returns
A reference to the GameObject of the newly created loading spinner

&nbsp;
&nbsp;
&nbsp;

## BeatSaberUI.CreateText
```cs
public static TextMeshProUGUI CreateText(RectTransform parent, string text, Vector2 anchoredPosition);
public static TextMeshProUGUI CreateText(RectTransform parent, string text, Vector2 anchoredPosition, Vector2 sizeDelta);
```
### Description
Creates a TextMeshProUGUI text component at the specified position

### Parameters
| Parameter        | Description                                                           |
|------------------|-----------------------------------------------------------------------|
| parent           | The RectTransform of the UI component you want to parent the text to. |
| text             | The text to be displayed.                                             |
| anchoredPosition | The position to anchor the newly created text.                        |
| sizeDelta        | The size of the newly created text.                                   |

### Returns
A reference to the newly created TextMeshProUGUI component
