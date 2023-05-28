# Rary.GL

Rary.GL is quite literally just a fork of PrismGraphics, so for everything except the `Terminal.cs` file, go to the <a href="https://github.com/Project-Prism/Prism-OS/blob/7a1b3aa4c092e1efc9c498b3cba75ddb03386cb3/DocFX/Articles/Graphics.md">PrismGraphics wiki.</a>

# High-res console implementation

The high-res console is handled by `Rary.GL.Terminal`. And it's designed so it could maybe have multiple Terminal instances at once.

## Terminal fields and methods

* `Rary.GL.SVGAIICanvas canvas` - The canvas that this terminal can draw on.
* `Rary.GL.Fonts.Font font` - The font that this terminal should draw with.
* `int CursorX` - Cursor X position, in pixels. Offset by Carriage return margins. Default is 0.
* `int CursorY` - Cursor Y position, in pixels. Offset by Carriage return margins. Default is 0.
* `ushort maxX` - Maximum X position, in pixels. Offset by Carriage return margins. Default is canvas width.
* `ushort maxY` - Maximum Y position, in pixels. Offset by Carriage return margins. Default is canvas height.
* `int CRLeftMargin` - Carriage return left margin, basically where should lines start horizontally.
* `int CRTopMargin` - Carriage return top margin, basically where should lines start vertically.
* `Rary.GL.Color ForegroundC` - Foreground color of the text produced by this terminal.
* `Rary.GL.Color BackgroundC` - Background color of the text produced by this terminal.
* `bool UImode` - Used for a stupid backspace hack. Set to false when you are outputting to the terminal, set to true when you are using something with backspaces
* `void Write(string s)` - Writes `s` to the virtual terminal.
* `void Write(string s, Rary.GL.Color fcolor, Rary.GL.Color bcolor` - Writes `s` to the virtual terminal with `fcolor` as text color, and `bcolor` as background color.
* `void WriteLine(string s)` - Writes `s` to the virtual terminal. Followed by a `\n`.
* `void WriteLine()` - Writes a newline or `\n` and nothing else.
* `void Clear()` - Clears the screen area for the virtual terminal. Starts at Carriage return margins, ends at `maxX` & `maxY`. And clears with `BackgroundC`.

## Creating a virtual terminal

You can create a new virtual terminal by creating a new instance of the `Rary.GL.Terminal` class.

Example:

```cs
Rary.GL.SVGAIICanvas canvas = new Rary.GL.SVGAIICanvas(1920,1080);
Rary.GL.Terminal term = new Rary.GL.Terminal(canvas, Rary.GL.Fonts.Font.Fallback);
```

Let's quickly go over everything in that example.

* `Rary.GL.SVGAIICanvas canvas` defines a new variable of type `Rary.GL.SVGAIICanvas`. This is what the terminal will draw on.
* `new Rary.GL.SVGAIICanvas(1920,1080)` defines a new instance of the `Rary.GL.SVGAIICanvas` class with a width of 1920 and height of 1080.
* `Rary.GL.Terminal term` defines a new variable of type `Rary.GL.Terminal`.
* `new Rary.GL.Terminal(canvas, Rary.GL.Fonts.Font.Fallback)` defines a new instance of the `Rary.GL.SVGAIICanvas` class that is going to use `canvas` as the canvas, and `Rary.GL.Fonts.Font.Fallback` as the font.

## Using the virtual terminal

<a href="#terminal-fields-and-methods">Terminal fields and methods</a> should have already explained literally everything you can do with the `Terminal` class, but here's a working example.


```cs
Rary.GL.SVGAIICanvas canvas = new Rary.GL.SVGAIICanvas(1920,1080);
Rary.GL.Terminal term = new Rary.GL.Terminal(canvas, Rary.GL.Fonts.Font.Fallback);

term.WriteLine("Cosmos & library booted, initialized canvas successfully, and initialized terminal successfully.");
```

> Notice how there is no `canvas.Update()` in there, that's because `term.Write()` automatically updates the canvas when it's finished.

That should be it.
