## Reference

### Core Functions

#### `nansen.load(filename, options)`
Load data from any supported file format.

**Syntax:**
```matlab
data = nansen.load(filename)
data = nansen.load(filename, Name=Value)
```

**Parameters:**
- `filename` (string|char): Path to file
- `options.Format` (char): Force specific format adapter
- `options.Language` (char): Force language ('matlab', 'python')

**Returns:**
- `data`: Loaded data in MATLAB format

**Examples:**
```matlab
data = nansen.load('data.roi');
data = nansen.load('data.mat', Format='RoiArray');
```

#### `nansen.save(filename, data, options)`
Save data to specified file format.

**Syntax:**
```matlab
nansen.save(filename, data)
nansen.save(filename, data, Name=Value)
```

**Parameters:**
- `filename` (string|char): Output file path
- `data`: Data to save
- `options.Overwrite` (logical): Allow overwriting [default: false]
- `options.Format` (char): Force specific format adapter

**Examples:**
```matlab
nansen.save('output.mat', data);
nansen.save('output.roi', data, Overwrite=true);
```

#### `nansen.dataio.createFileAdapter(filename, options)`
Create FileAdapter instance for manual control.

**Syntax:**
```matlab
adapter = nansen.dataio.createFileAdapter(filename)
adapter = nansen.dataio.createFileAdapter(filename, Name=Value)
```

**Parameters:**
- `filename` (string|char): File path
- `options.Writable` (logical): Enable writing [default: false]
- `options.Format` (char): Force specific adapter

**Returns:**
- `adapter`: FileAdapter instance

#### `nansen.dataio.registerInteractive()`
Open interactive dialog for registering new FileAdapters.

**Syntax:**
```matlab
nansen.dataio.registerInteractive()
```

Opens a GUI dialog for entering adapter configuration.

#### `nansen.dataio.listSupported()`
List all supported file formats.

**Syntax:**
```matlab
formats = nansen.dataio.listSupported()
nansen.dataio.listSupported()  % Display in command window
```

**Returns:**
- `formats` (table): Table with Extension, DataType, Description, Language columns

### FileAdapter Methods

#### `adapter.load()`
Load data from file.

**Returns:**
- `data`: File contents in appropriate MATLAB format

#### `adapter.save(data)`
Save data to file.

**Parameters:**
- `data`: Data to save

#### `adapter.canWrite()`
Check if adapter supports writing.

**Returns:**
- `tf` (logical): True if writing supported

#### `adapter.hasView()`
Check if adapter supports viewing.

**Returns:**
- `tf` (logical): True if viewing supported

#### `adapter.view()`
Open file in appropriate viewer.

#### `adapter.getInfo()`
Get adapter information.

**Returns:**
- `info` (struct): Adapter metadata

### FileAdapter Directory Structure

```
+AdapterName/
├── fileadapter.json    % Configuration (required)
├── read.m              % Read function (required)
├── write.m             % Write function (optional)
└── view.m              % View function (optional)
```

#### Configuration Schema (`fileadapter.json`)

```json
{
    "name": "AdapterName",
    "extensions": ["ext1", "ext2"],
    "dataType": "DataTypeName",
    "description": "Human readable description",
    "version": "1.0.0",
    "author": "Author Name",
    "language": "matlab"
}
```

---