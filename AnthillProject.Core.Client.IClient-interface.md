The IClient interface provides some functionality for creating clients. It is initialized shortly after everything else.
In this initialization, the client should create a window, set all the rendering and events up, and block the main thread from continuing.
It inherits from IInitializable.

`public interface IClient : IInitializable`

### Methods:
| Name  | Description | Type |
|-|-|-|
| PlayAudioFromIWaveProvider(IWaveProvider) | Plays an audio sample from the specified NAudio wave provider.| void |
### Events:
| Name  | Description | Type |
|-|-|-|
|OnKeyboardKeyDown| Invoked when a keyboard key is pressed. |Action<IKeyboard, Key>|
|OnKeyboardKeyUp| Invoked when a keyboard key is released. |Action<IKeyboard, Key>|
|OnMouseDown| Invoked when a mouse button is pressed. |Action<IMouse, MouseButton>|
|OnMouseUp| Invoked when a mouse button is released. |Action<IMouse, MouseButton>|
|OnMouseClick| Invoked when a mouse clicks on something. Position is provided in the third parameter. |Action<IMouse, MouseButton, Vector2>|
|OnMouseDoubleClick| Invoked when a mouse double-clicks on something. Position is provided in the third parameter. |Action<IMouse, MouseButton, Vector2>|
|OnMouseMove| Invoked when a mouse moves. |Action<IMouse, Vector2>|
|OnMouseScroll| Invoked when a mouse scroll wheel is scrolled. |Action<IMouse, ScrollWheel>|
|OnExit| Invoked when the window closes. |Action|