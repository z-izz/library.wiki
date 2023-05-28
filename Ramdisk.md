> Warning: Ramdisk might not be working very well at times.

> Also, Ramdisk doesn't have support for subdirectories.

# The Ramdisk

## Creating a new ramdisk

Ramdisks are defined by a `Rary.Ramdisk` class. `Ramdisk` provides a base for a Ramdisk. It includes `RootDir`, `ListRD()`, `WriteText()`, `ReadText()`, `ReadBytes()`, and `FileExists()`.

### Ramdisk fields and methods

* `Dictionary<string, string> RootDir` - The actual Ramdisk. Yes. The Ramdisk class is a front-end for a Dictionary.
* `string[] ListRD()` - Returns the Key names of everything in `RootDir`.
* `void WriteText(string file, string contents)` - Create/overwrites `file` key with `contents` value.
* `string ReadText(string file)` - Returns the value of key `file` in a string.
* `byte[] ReadBytes(string file)` - Returns the value of key `file` in a byte array.
* `bool FileExists(string file)` - Returns whether or not a key with the name of `file` exists in `RootDir`.

## Creating an instance of the `Ramdisk` class

You can create a new ramdisk by creating an instance of the `Rary.Ramdisk` class.

Example:

```cs
Rary.Ramdisk rd = new Rary.Ramdisk();
```

Let's quickly go over everything in that example.

* `Rary.Ramdisk rd` defines a new variable of type `Rary.Ramdisk`.
* `new Rary.Ramdisk` defines a new instance of the `Rary.Ramdisk` class.

## Using the Ramdisk

<a href="#ramdisk-fields-and-methods">Ramdisk fields and methods</a> should have already explained literally everything you can do with the `Ramdisk` class, but here's a working example.


```cs
Rary.Ramdisk rd = new Rary.Ramdisk();
rd.WriteText("hello.txt", "Hello, world!");
Console.WriteLine(rd.ReadText("hello.txt")); // only works without high-res console
Console.WriteLine(rd.ReadBytes("hello.txt")[0]); // only works without high-res console
Console.WriteLine(rd.FileExists("hello.txt")); // only works without high-res console

foreach (string file in rd.ListRD()) {
    Console.WriteLine(file);
}
```

That should be it.