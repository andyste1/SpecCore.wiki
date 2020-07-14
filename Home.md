## Introduction
SpeccyEngine is a simple game engine inspired by the Sinclair Basic programming syntax used on the Sinclar ZX Spectrum computer from the 1980s. You can use this engine to create games (and other programs for that matter) that are reminiscent of ZX Spectrum programs. 

The screen is a 60x40 character (480x320 pixel) screen, with each character being "printable", either with an ASCII character or a "user defined graphic" character. Characters can have a foreground and background colour, and have attributes such as "flash" or "invert". A handful of basic shapes can also be drawn, such as lines and ellipses.

The game engine's "game loop" runs at 4fps by default, but this is configurable (depending on the style of game you are writing, and how "nostalgic" you feel). It seems to be stable up to around 18fps but struggles beyond this.

## Getting Started
Download the source and compile it. You'll find a few basic examples that you can try - edit MainWindow.xaml.cs code-behind, and uncomment one of the lines *only* in the constructor.

To write your own game or program, add a class that inherits from SpeccyEngine. Implement the necessary constructor, and override the Init() and DoFrame() methods. The class should look something like this:-

    public class HelloWorld : SpeccyEngine
    {
        public HelloWorld(Window window)
            : base(window)
        {
        }
        
        protected override void Init()
        {
        }    
        
        protected override async void DoFrame()
        {
        }
    }

Note the "async" keyword on DoFrame().    

Wire this up to the UI. Open up the main window code-behind (MainWindow.xaml.cs) and add this line to the constructor, immediately before *InitializeComponent()*:-

    new HelloWorld(this);

Running this program will result in a white screen and nothing else. This is a good sign that things are working - now you just need to add code to the above methods to make it do something interesting! This involves writing regular C# code, and utilising methods and properties exposed by the SpeccyEngine base class, for displaying graphics, capturing keypresses, and so on.

### Init()
This is where you initialise your game or program before it starts. Init() runs once, and once only, at startup. You'll rarely use this to be honest - most of the time you could use the constructor to initialise your variables. 
Init() does provide access to the UI if you need it, but again this probably isn't that useful. You could use it to display a "welcome" screen displaying a high score table, where the user presses a key to start the game. However when the game ends, you'd want to return to the same welcome screen, but Init() isn't called again.

### DoFrame()
This is where you render a frame. The method is called four times per second (by default), giving you an experience similar to the kind of games you would spend hours typing in from "ZX Spectrum Magazine".
  
Think of DoFrame() as the place where you move an enemy spaceship one step to the left, or move the player's character whenever a cursor key is pressed. It's important to understand that whatever graphical operations you perform in here won't result in anything appearing on the screen until DoFrame() exits, allowing the underlying framework to refresh the screen. The code you write in here "blocks" the application, so it is important that you don't do too much, exceeding the frame time (250ms, when FPS=4). 

Take a look at this code:-

    public override async DoFrame()
    {
        for (var col = 0; col < 20; col++)
        {
            Print(0, col, "*");
            Thread.Sleep(100);
        }
    }
    
Now, you might expect to see an asterisk travelling across the screen over the course of two seconds, but that's not what will happen. Instead, when DoFrame() exits, you'll see all twenty asterisks appear at the same time. Additionally, that Thread.Sleep() will just slow things right down, effectively dropping the frame rate to one every two seconds.

Incidentally, the correct way to achieve this moving asterisk would be something like this:-

    private int _col;
    ...

    public override async DoFrame()
    {
        Print(0, _col, "*");
        _col++;
    }
(You might also want to change the frame rate to 10, to achieve a timing comparable to the earlier code snippet).


## Programming Guide
If you know C# then there isn't much to SpeccyEngine at all, so I suggest you just read through the following section to learn the methods and properties that are available to you..

### Miscellanous
#### Clear(Color)
The Clear() method accepts a System.Windows.Media.Color type and will clear entire screen, setting it to this colour.

#### Scroll()
The Scroll() method will scroll the entire screen up one row. The bottom row of the screen will be set to the current Paper colour.

#### Beep(int frequency, int duration)
Produces a beep sound at the given frequency, and for the given duration (in milliseconds). 

#### SetFps(int fps)
This sets the number of times that DoFrame() is called per second. It seems to be reliable up to around 18fps. Values higher than this have little to no effect.

#### RestoreFps()
Restores the frame count to the default value (4, at the time of writing this).


### Printing Text and Graphics*
This is what you'll use the most, and allows you to display text and graphics* on the screen. The screen consists of 2,400 characters, arranged into 40 rows x 60 columns. You can print text of any colour to any of these positions.
**The term "graphics" is used loosely here, and refers to a "user defined graphic" character that gets displayed on the screen, just like any other ASCII character.*

#### Print(int row, int column, string text)
Prints the given text at the given row and column, using the current Paper and Pen colours. Row and column numbers start at 0, so the row must be 0-39 and the column must be 0-59. Example:-

    Print(0, 0, "Hello");
Will print the word "Hello" in the top-left corner of the screen.

##### Notes

 - If the text is too long to fit on the remaining line, it will be truncated at the right-hand edge of the screen. It will *not* wrap to the next line.
 - Printing over existing text will normally overwrite that text, unless the current paper colour is *Colors.Transparent*.

#### Pen
This property lets you set the foreground colour, which will be applied to any text displayed by all successive calls to Print(). The value is a System.Windows.Media.Color type. E.g.

    Pen = Colors.Red;

#### Paper
This property lets you set the background colour, which will be applied to text displayed by all successive calls to Print(). The value is a System.Windows.Media.Color type. E.g.

    Paper = Colors.Yellow;

#### Flash
This boolean property lets you set the "flash" mode, which will be applied to all text displayed by all successive 'Print' method calls. When true, the text will alternately switch its foreground and background colours, every half a second approx.

    Flash = true;
*Setting Flash to false does not stop already-printed text from flashing. The updated value will only affect text output by subsequent calls to Print().*

#### GetTextCell(int row, int column)
Returns information about the character at the given screen position. Often used for "collision detection" during games. Row and column numbers start at 0, so the row must be 0-39 and the column must be 0-59. 
The TextCell object returned by this method exposes a number of useful properties about the character at that position:-

 - **Pen** - the character's foreground colour
 - **Paper** - the character's background colour
 - **Flash** - whether the character's "flash" attribute is set
 - **Invert** - whether the character's "invert" attribute is set
 - **Character** - the character (text) at that position
 - **IsGraphicChar** - indicates whether or not the character is a "user defined graphic" character. If you use this method to query a position where you've printed user defined graphic "¬B" (see later section on user defined graphics), then Character will equal "B" and IsGraphicChar will equal true.

Example:-

    var info = GetTextCell(_playerRow, _playerCol);
    if (info.Character == "*")
       ...


### Other Drawing
#### Plot(int x, int y)
This method plots a single pixel point on the screen, using the current Pen colour. Example:-

    Pen = Colors.Purple;
    Plot(150, 83);

#### Line(int x1, int y1, int x2, int y2)
This method draws a line between (x1,y1) and (x2,y2), using the current Pen colour.

#### Circle(int x, int y, int radius)
This method draws a circle with the given radius and centred on (x,y), using the current Pen colour.

#### Ellipse(int x, int y, int radiusX, int radiusY)
This method draws an ellipse with the given radii and centred on (x,y), using the current Pen colour.

##### Notes
* X values must be in the range 0 to 479, and Y values must be in the range 0 to 319. *Remember that the screen is 60x40 characters, and each character consists of 8x8 pixels*.
* The attributes Paper, Flash and Invert have no effect on drawing methods
* Lines and points can be drawn on top of existing text. However text printed on top of drawn shapes will normally replace those sections of the shape, unless the current paper colour is *Colors.Transparent*
* Shapes will be clipped if they run off the edges of the screen, rather than throw an error.


### Handling the keyboard
#### Dealing with keypresses
In a game loop you might want to use the cursor keys to control movement of the player's character. This is the kind of pattern you would use:-

    // Vars holding player position, probably initialised somewhere.
    int _playerRow, _playerCol; 
    ...
    
    // Remove the player's "character"
    Print(_playerRow, _playerCol, " ");
    
    if (LastKeyPress == Keys.Up && _playerRow > 0)
    {
        _playerRow--;
    }
    else if (LastKeyPress == Keys.Down && _playerRow < 39)
    {
        _playerRow++;
    }
    ...
    // Redraw the player's character
    Print(_playerRow, _playerCol, "*");
        

#### Capturing user input
Let's say you want to ask for the user's initials to add to a high score table. This is how you do it (note the 'async' keyword):-

    var _userName = await InputAsync(10, 20, 3);
This will display a flashing cursor on the screen at row=10, column=20, allowing a maximum of 3 characters to be typed in. The user must press Enter to submit the input.

InputAsync() blocks the current call to DoFrame() while it collects the user input, i.e. no further "frames" will be rendered while accepting user input.

### Glyphs
The Print() method can output any ASCII characters, and in typical ZX Spectrum fashion it was common to see characters, spaceships, bullets, and so on, represented by regular characters. Additionally, SpeccyEngine provides a number of "glyph" characters, based on the original Spectrum glyphs and consisting of shapes that you might find useful when rendering a game screen. Glyphs are printed using a special notation, for example:-

    Print(0, 0, "¬J");
Will print an upward "step" shape. 
There are 24 glyphs in total, assigned to the letters A to X, which should be preceded by the "¬" character when printing:

![Built-in glyphs](https://github.com/andyste1/SpecCore/blob/master/SpeccyEngine%20glyphs.png?raw=true)

### User-defined graphics
In addition to the built-in glyphs, you can also design your own graphics characters. A  character is made up of an 8x8 grid of pixels, and this is how you create one:-

    var missile = new[]
       {
          "00011000",
          "00011000",
          "00111100",
          "00011000",
          "00011000",
          "00011000",
          "00111100",
          "01100110",
       };
    SetGraphicGlyph('a', missile);

An array of eight strings is created, with each string containing eight 0s or 1s. This is the pixel design - if you squint really hard, it might just resemble a missile.
Next, call the **SetGraphicGlyph()** method, passing it the character you want to assign the graphic to, and the pixel array. The first parameter is a char type, and must be a *lowercase alphabetical character* (a-z).
Print the user-defined graphic in the same way as the built-in glyphs, but specifying a lowercase character:-

    Print(0, 0, "¬a");

This will result in our missile graphic (which with hindsight could be misinterpreted as something else):-

![Rocket](https://github.com/andyste1/SpecCore/blob/master/SpeccyEngine%20rocket.png?raw=true)

### "Out of frame" animations
As you saw earlier, DoFrame() is used for animating the game one frame at a time. But what happens when the player's spaceship is hit by a bomb and you want to display a nice explosion animation? Doing this one frame at a time would quickly become tiresome, involving numerous state variables. This is where the methods **RunOutOfFrameAnimationAsync()** and **ForceFrame()** come in.

These methods let you perform a series of "inline" screen printing or drawing operations, during one frame. Note that the app will still "block" while this code is running, but unlike the earlier example of the moving asterisk, here you *can* update the screen during the inline animation. Here's an example:-

    public override async void DoFrame()
    {
        ...
        if (playerHitByBomb)
        {
            await RunOutOfFrameAnimationAsync(() => RenderPlayerExplosion());
        }
        ...
    }

    ...

    private void RenderPlayerExplosion()
    {
        var rnd = new Random();
        
        //  Get the player's position as x,y pixel coordinates
        var x = _playerCol * 8;
        var y = _playerRow * 8;
        
        for (var i = 0; i < 100; i++)
        {
            // Draw a line of random length, starting from x,y, alternating
            // between orange and yellow.
            Pen = i % 2 == 0 ? Colors.Orange : Colors.Yellow;
            Line(x, y, x + rnd.Next(100) - 50, y + rnd.Next(100) - 50);
            
            // Add a small delay between drawing each line, to slow the animation
            // down a little.
            // Remember, this code is being run within a single "frame", so the 
            // usual FPS doesn't apply here. Without a delay, the lines would be
            // drawn far too quickly.
            Thread.Sleep(30);
            
            // This tells the framework that you want to render what's been
            // printed or drawn so far. In this case, the newly drawn line will
            // appear on the screen.
            ForceFrame();
        }
    }
