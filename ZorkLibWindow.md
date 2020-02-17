### `bool  IsKeyDown(UINT32 key)`
Returns _true_ if the **key** corresponding to [Virtual Key Codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) is currently pressed down.

### `Bitmap LoadBitmap(std::wstring filePath, DirectXAccess* pDirectX)`
Loads a bitmap from the absolute or relative **filePath**, the resource is bound to the **DirectX-RenderContext** and cannot be shared with other render targets.

## `class  SimpleRenderer`

### `ID2D1SolidColorBrush*  ToColorBrush(Color  color)`
Converts **color** to a _SolidColorBrush_ which is bound to the DirectX-RenderContext. 


### <a name="DrawRectangle"></a> `void  DrawRectangle(Rectangle rect, Color  color, float  angle = 0.f, float  strokeWidth = 1.f)`
Draws the outline of a rectangle.

| Parameters | Description |
|--|--|
|**ZorkLib::Rectangle rect**| The rectangle to draw. |
|**ZorkLib::Color**|The color in which the rectangle will be drawn.|
|**float angle**| The angle in which the rectangle will be rotated clock-wise. Measured in degrees, a full rotation goes from 0.f to 360.f. Default is no rotation.|
|**float strokeWidth**|The thickness of the outline. If window-size and renderer-size match, the default is 1 pixel.

### `void  DrawRectangleOuter(Rectangle  rect, Color  color, float  angle = 0.f, float  strokeWidth = 1.f)`
See [DrawRectangle](#DrawRectangle). This function draws the outline growing towards the outside of the rectangle

### `void  DrawRectangleInner(Rectangle  rect, Color  color, float  angle = 0.f, float  strokeWidth = 1.f)`
See [DrawRectangle](#DrawRectangle). This function draws the outline growing towards the inside of the rectangle.
