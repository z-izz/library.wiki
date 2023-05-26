# The HFS

The HFS is a way of managing files & devices within Cosmos. It is an abstraction layer over the Cosmos VFS and the devices.

In the HFS, devices are not stored in /dev/, instead, devices are stored in /.
Similarly, the Cosmos VFS is abstracted into /vfs/.

Note how the HFS uses Unix paths /, /vfs, etc, instead of DOS paths 0:\, 1:\, etc.

## `HFS(string startpath)`

Initializes the new instance of the HFS. Automatically ran on `new()` value for an instance.

`HFS()` first initializes a new VFS and registers it. If HFS crashes while initializing, try to see if your OS inits a VFS before/after HFS does.

Then, it initializes a manager for the devices stored in /, the device manager is a manager for all the devices, making sure they are accessible at all times, and able to be written and read from using stdin and stdout.

## `HFSDirType DetermineDirType(string path)`

This returns one of two items in the `HFSDirType` enum, basically, all this method does is: if path starts with `/vfs`, then it returns `HFSDirType.VFS`, otherwise, it returns `HFSDirType.Devices`.

## `string ExpandPath(string path)`

This method creates a complete path by attaching the `this.Path` StringBuilder to the path, which should return a complete path. This is probably not fool-proof, as if `path` starts with /, it just returns path.

## `string ConvertToDOSPath(string path)`

This method converts an abstracted VFS path (`/vfs/Kudzu.txt`, for example), and converts it into a raw VFS or DOS path. This is done by replacing / with \, then replacing \vfs\ with 0:\. If it's not a valid VFS path, for example it's trying to do `/console`, it will simply throw a new exception.

## `void AddPathDir(string dir)`

This method appends `dir` to the `this.Path` StringBuilder object. Followed by a `/`.

## `void GoBackOneLayer()`

This method is basically `cd ..`. It can turn /vfs/TEST/DirInTest/ become /vfs/TEST/. It does this by making a `List<string>` containing `Path.ToString()` spliced by `/`. Then it removes the last item in the List, after that it just appends a `/` again.

## `string[] ListFiles(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply returns `Directory.GetFiles(ConvertToDOSPath(fullPath))`

### Devices

If it's in Devices dir type, then it just returns each device in devmanager.devices. Although devices are expected to to have full path, so like /console, so it replaces / with nothing. Then it just returns a string array of the names of each device.

## `string[] ListDirs(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply returns `Directory.GetDirectories(ConvertToDOSPath(fullPath))`

### Devices

Since the fact that you cannot create directories on /, it returns `vfs` and nothing else.

## `bool DirExists(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply returns `Directory.Exists(ConvertToDOSPath(fullPath))`

### Devices

Since the fact that you cannot create directories on /, it returns whether if fullPath is `/vfs/`.

## `void CreateDir(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply does `Directory.CreateDirectory(ConvertToDOSPath(fullPath))`

### Devices

Since the fact that you cannot create directories on /, it throws an exception.

## `void DeleteDir(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it does a fully recursive VFS directory delete, deleting every file inside every directory.

### Devices

It removes every single device from the device manager.

## `void Write(string path, string contents)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply does `File.WriteAllText(ConvertToDOSPath(fullPath))`

### Devices

If it's in Devices dir type, then it will call `devmanager.Write(path,contents)`, from there, devmanager calls the device's stdin function.

## `string Read(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply returns `File.ReadAllText(ConvertToDOSPath(fullPath))`

### Devices

If it's in Devices dir type, then it will call `devmanager.Read(path)`, from there, devmanager calls the device's stdout function.


## `void Delete(string path)`

This method works differently if it's running in a VFS or in the Devices area.

### VFS

If it's in VFS dir type, then it simply does `File.Delete(ConvertToDOSPath(fullPath))`

### Devices

If it's in Devices dir type, then it will call `devmanager.Delete(path)`, from there, devmanager removes the device from the registered device list.