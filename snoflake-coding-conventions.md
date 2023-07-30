This project mostly follow [raylib](https://github.com/raysan5/raylib) coding conventions.

Code element | Convention | Example
--- | :---: | ---
Macros | ALL_CAPS | `#define MIN(a,b) (((a)<(b))?(a):(b))`
Defines | ALL_CAPS | `#define PLATFORM_DESKTOP`
Variables | camelCase | `i32 screenWidth = 0;`, `f32 targetFrameTime = 0.016f;`
Local variables | camelCase | `Vec2 playerPosition = { };`
Global variables | camelCase | `bool8 windowReady = false;`
Constants | camelCase | `const i32 maxValue = 8;`
Pointers | Pascalcase* pointer | `Texture2D* array = nullptr;`
float values | always x.xf | `f32 gravity = 10.0f`
Operators | value1 * value2 | `i32 product = value * 6;`
Operators | value1 / value2 | `i32 division = value / 4;`
Operators | value1 + value2 | `i32 sum = value + 10;`
Operators | value1 - value2 | `i32 res = value - 5;`
Enum | Pascalcase | `enum TextureFormats`
Enum members | ALL_CAPS | `PIXELFORMAT_RGBA8`
Struct | Pascalcase | `struct Texture2D`, `struct Font`
Struct members | camelCase | `texture.width`, `color.r`
Functions | Pascalcase| `InitWindow()`, `LoadImageFromMemory()`
Functions params | camelCase | `width`, `height`
Ternary Operator | (condition) ? result1 : result2 | `printf("Value is 0: %s", (value == 0) ? "yes" : "no");`

_NOTE: Avoid ~~`using namespace`~~_
```cpp 
using namespace std;
```

- Some other conventions to follow:
	 - **ALWAYS** initialize all defined variables.
	 - **Do not use TABS**, use 4 spaces instead.
	 - Avoid trailing spaces, please, avoid them
	 - Control flow statements always are followed **by a space**:

```cpp
if (condition) {
	value = 0;
}

while (!WindowShouldClose()) {

}

for (int i = 0; i < NUM_VALUES; i++) {
	printf("%d", i);
}

// Be careful with the switch formatting!
switch (value) {
    case 0: {

    } break;
    case 2: break;
    default: break;
}
```

 - When dealing with braces or curly brackets, open-close them in aligned mode (Functions):
```cpp
void SomeFunction()
{
   // TODO: Do something here!
}
```

* Naming Convention
	- Directories will be named using `snake_case`: `resources/models`, `resources/fonts`
	- Files will be named using `snake_case`: `main_title.png`, `cubicmap.png`, `sound.wav`

_NOTE: Avoid any space or special character in the files/dir naming!_ 

## Games/Examples Directories Organization Conventions
  
 - Data files should be organized by context and usage in the game, think about the loading requirements for data and put all the resources that need to be loaded at the same time together.
 - Use descriptive names for the files, it would be perfect if just reading the name of the file, it was possible to know what is that file and where fits in the game.
 - Here it is an example, note that some resources require to be loaded all at once while other require to be loaded only at initialization (gui, font).
  
```
resources/audio/fx/long_jump.wav
resources/audio/music/main_theme.ogg
resources/screens/logo/logo.png
resources/screens/title/title.png
resources/screens/gameplay/background.png
resources/characters/Player.png
resources/characters/enemy_slime.png
resources/common/font_arial.ttf
resources/common/gui.png
```