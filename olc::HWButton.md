This structure represents the state of a keyboard or mouse button.

```cpp
struct HWButton
{
	bool bPressed = false;	// Set once during the frame the event occurs
	bool bReleased = false;	// Set once during the frame the event occurs
	bool bHeld = false;	// Set true for all frames between pressed and released events
};
```
It's fairly self explanatory!