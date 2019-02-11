## Setting Up
### [[olc::rcode]] Construct(uint32_t screen_w, uint32_t screen_h, uint32_t pixel_w, uint32_t pixel_h)
Construct a PixelGameEngine window which is **screen_w** x **screen_h** [[olc::Pixel]]s in size. Each [[olc::Pixel]] is defined a being **pixel_w** x **pixel_h** "screen pixels", i.e those native to your monitor. Therefore you can calculate the size of your window in "screen pixels" as being (**screen_w** * **pixel_w**) x (**screen_h** * **pixel_h**). This function will internally prepare the PixelGameEngine for starting. If it can't do this it will return olc::FAIL, otherwise olc::OK.

### [[olc::rcode]] Start()
Starts the prepared PixelGameEngine. This will create the window, and create a context for internal rendering, then start the main game engine thread. This function will block until it returns. If the PixelGameEngine ran succesfully it will return olc::OK. If for any reason it could not start, for example inadequate resources, it will return olc::FAIL.

```cpp
int main()
{
	Example demo;
	if (demo.Construct(256, 240, 4, 4))
		demo.Start();
	return 0;
}
```


## Adding Functionality
On its own, the PixelGameEngine does nothing. It is a C++ class that you must inherit from and optionally override the following three members.

```cpp
class Example : public olc::PixelGameEngine // Note olc::PixelGameEngine is inherited from
{
public:
	Example()
	{
		sAppName = "Example"; // You can name your application here
	}

public:
	bool OnUserCreate() override
	{
		// Called once at the start, so create things here
		return true;
	}

	bool OnUserUpdate(float fElapsedTime) override
	{
		// called once per frame
		return true;
	}

        // Optional!
        bool OnUserDestroy() override
	{
		// Called when window is closed
		return true;
	}
};
```

### virtual bool OnUserCreate()
If the engine successfully starts, this function is called before the main game loop begins. It gives you the opportunity to load resources. You can still load resources later but this is a convenient place to do so. If you return false form this function, the PixelGameEngine will stop (and Start() will return), so its important to return true to keep the PixelGameEngine running. Note: this function is called from the thread that runs the game loop, so memory/context/thread sensitive operations performed here, persist into the main game loop. For example, if you need to interact with hardware, this would be an ideal place to establish communication with it.

```cpp
bool OnUserCreate() override
{
        Ball.x = 50.0f;
        Ball.y = 50.0f;
        Ball.speed = 10.0f;
	return true;
}
```
### virtual bool OnUserUpdate(float fElapsedTime)
This is the core PixelGameEngine function. It is called once per "frame" in your application. Here is where you would perform your game updates and drawing operations. the parameter **fElapsedTime** represents the time elapsed in seconds since the last time this function was called. This value can be used to accommodate fluctuations in resource availability and duration of this function. For example, consider moving a ball across the screen with a constant "apparent" speed. Simply moving the ball N pixels each frame will work, but will not look consistent. Since Distance (m) = Speed (m/s) * Time (s), we can deduce that the number of pixels required to move varies based on time.

```cpp
bool OnUserUpdate(float fElapsedTime) override
{
        // Integrate Ball position with respect to time
        Ball.x += Ball.speed * fElapsedTime;
        Ball.y += Ball.speed * fElapsedTime;
      
        // Draw Ball
        ...
	return true;
}
```

When you wish to exit the PixelGameEngine (from perhaps an in-game menu), you can return false from this function, otherwise return true to keep the engine running.

### virtual bool OnUserDestroy()
This method is mostly optional, but is called when the user closes the PixelGameEngine window, giving you the opportunity to unload resources, disconnect from hardware and be an all round tidy programmer. You can veto the closing action by returning false. This will stop the PixelGameEngine from closing, otherwise, return true to allow the application to exit gracefully. Note: In many javidx9 videos you do not see this function being used. Closing the window will in turn exit the process, thus clearing up any trivially allocated memory automatically. However be cautious if you are doing more sophisticated things with memory or connected devices.

## User Input
The PixelGameEngine presents easy to use methods to access the state of the keyboard and mouse for the current frame. There is no such thing as an event in PixelGameEngine, instead for a specific button you can determine if it was held down, pressed or released for that frame. Events therefore are actions triggered based on the state of these flags. Buttons return a [[olc::HWButton]] object that contains these flags.

### [[olc::HWButton]] GetKey([[olc::Key]] k)
Returns the state of a specific key **k**. PixelGameEngine provides convenience constants to access specific keys. These are listed here [[olc::Key]]
### [[olc::HWButton]] GetMouse(uint32_t b)
### int32_t GetMouseX()
### int32_t GetMouseY()

## Environment 
### int32_t ScreenWidth()
### int32_t ScreenHeight()
### int32_t GetDrawTargetWidth()
### int32_t GetDrawTargetHeight()
### [[olc::Sprite]]* GetDrawTarget()
### void SetDrawTarget([[olc::Sprite]] *target)
### void SetSubPixelOffset(float ox, float oy)
		
## Blending Routines		
### void SetPixelBlend(float fBlend)
### void SetPixelMode([[olc::Pixel::Mode]] m)
### void SetPixelMode(std::function<olc::Pixel(const int x, const int y, const [[olc::Pixel]]& pSource, const [[olc::Pixel]]& pDest)> pixelMode)
### [[olc::Pixel::Mode]] GetPixelMode()

## Drawing Routines
### void Clear([[olc::Pixel]] p)
### virtual bool Draw(int32_t x, int32_t y, [[olc::Pixel]] p = olc::WHITE)
### void DrawLine(int32_t x1, int32_t y1, int32_t x2, int32_t y2, [[olc::Pixel]] p = olc::WHITE)
### void DrawCircle(int32_t x, int32_t y, int32_t radius, [[olc::Pixel]] p = olc::WHITE)
### void FillCircle(int32_t x, int32_t y, int32_t radius, [[olc::Pixel]] p = olc::WHITE)
### void DrawRect(int32_t x, int32_t y, int32_t w, int32_t h, [[olc::Pixel]] p = olc::WHITE)
### void FillRect(int32_t x, int32_t y, int32_t w, int32_t h, [[olc::Pixel]] p = olc::WHITE)
### void DrawTriangle(int32_t x1, int32_t y1, int32_t x2, int32_t y2, int32_t x3, int32_t y3, [[olc::Pixel]] p = olc::WHITE)
### void FillTriangle(int32_t x1, int32_t y1, int32_t x2, int32_t y2, int32_t x3, int32_t y3, [[olc::Pixel]] p = olc::WHITE)
### void DrawSprite(int32_t x, int32_t y, [[olc::Sprite]] *sprite, uint32_t scale = 1)
### void DrawPartialSprite(int32_t x, int32_t y, [[olc::Sprite]] *sprite, int32_t ox, int32_t oy, int32_t w, int32_t h, uint32_t scale = 1)
### void DrawString(int32_t x, int32_t y, std::string sText, [[olc::Pixel]] col = olc::WHITE, uint32_t scale = 1)
