# File Adapters

## Overview

FileAdapters provide a unified interface for reading and writing different file formats in NANSEN. They automatically handle format detection and provide consistent `nansen.load()` and `nansen.save()` functions regardless of the underlying file type.

---

## Tutorials

### Getting Started with FileAdapters

Learn how to use FileAdapters to load and save data in just a few steps.

#### Loading Your First File
```matlab
% Load any supported file format
data = nansen.load('mydata.roi');

% Check what's in your data
disp(data)
```
Note: in this example 'mydata.roi' has already been mapped to a File Adapter (specified in JSON XXXX). 
For new files, we can select the File Adapter or create a new one (see Creating Your First FileAdapter)

#### Saving Data
```matlab
% Save data in any supported format
nansen.save('output.mat', data);

% Save in a different format
nansen.save('output.json', data);
```

#### Working with Specific Adapters
```matlab
% Create a specific file adapter for more control
adapter = nansen.dataio.createFileAdapter('data.roi');
data = adapter.load();

% Check adapter capabilities
if adapter.canWrite()
    adapter.save(modifiedData);
end
```

### Creating Your First FileAdapter

This tutorial walks you through creating a custom FileAdapter for a simple CSV-like format with JSON metadata.

#### Example File Format

Let's create an adapter for files with this structure:

```json
// example_data.myformat
{
  "metadata": {
    "description": "Sample time series data",
    "sampleRate": 1000,
    "channels": ["voltage", "current"]
  },
  "data": [
    [0.001, 1.2, 0.3],
    [0.002, 1.1, 0.35],
    [0.003, 0.9, 0.4]
  ]
}
```

#### Step 1: Register the Adapter Interactively

```matlab
% Open the interactive registration dialog
nansen.dataio.registerInteractive();
```

This opens a dialog where you fill in:
- **Name**: MyFormat
- **Extensions**: myformat
- **Data Type**: TimeSeriesData  
- **Description**: JSON format with metadata and numeric data

#### Step 2: Implement the Read Function

After registration, MATLAB automatically creates this structure:
```
+MyFormat/
├── fileadapter.json
└── read.m          % Opened automatically in editor
```

Fill in the `read.m` function:

```matlab
function data = read(filename)
%READ Read MyFormat file
%   data = read(filename) reads a MyFormat file and returns a structure
%   with metadata and data fields.

    % Read JSON file
    fileContent = fileread(filename);
    jsonData = jsondecode(fileContent);
    
    % Extract metadata and data
    data = struct();
    data.metadata = jsonData.metadata;
    data.time = jsonData.data(:, 1);
    data.channels = struct();
    
    % Map data to channel names
    for i = 1:length(jsonData.metadata.channels)
        channelName = jsonData.metadata.channels{i};
        data.channels.(channelName) = jsonData.data(:, i+1);
    end
end
```

#### Step 3: Test Your Adapter

```matlab
% Test with the example file
data = nansen.load('example_data.myformat');

% Verify the structure
disp(data.metadata)
plot(data.time, data.channels.voltage)
```

#### Step 4: Add Write Support (Optional)

Create `write.m` in the same directory:

```matlab
function write(filename, data)
%WRITE Write data to MyFormat file
%   write(filename, data) saves data to a MyFormat JSON file

    % Reconstruct the file format
    output = struct();
    output.metadata = data.metadata;
    
    % Combine time and channel data
    channelNames = fieldnames(data.channels);
    dataMatrix = [data.time];
    
    for i = 1:length(channelNames)
        dataMatrix = [dataMatrix, data.channels.(channelNames{i})];
    end
    
    output.data = dataMatrix;
    
    % Write JSON file
    jsonText = jsonencode(output, 'PrettyPrint', true);
    
    fid = fopen(filename, 'w');
    fprintf(fid, '%s', jsonText);
    fclose(fid);
end
```

---

## How-to Guides

### How to Register a FileAdapter Programmatically

```matlab
% Create the adapter directory structure
adapterName = 'MyFormat';
adapterDir = fullfile('+', adapterName);
mkdir(adapterDir);

% Create configuration
config = struct();
config.name = 'MyFormat';
config.extensions = {'myformat'};
config.dataType = 'TimeSeriesData';
config.description = 'JSON format with metadata';

% Save configuration
configFile = fullfile(adapterDir, 'fileadapter.json');
jsonText = jsonencode(config, 'PrettyPrint', true);

fid = fopen(configFile, 'w');
fprintf(fid, '%s', jsonText);
fclose(fid);

% Register with nansen
nansen.dataio.discoverAdapters();
```

### How to Handle File Format Variations

When your file format has multiple variations, use optional parameters:

```matlab
function data = read(filename, options)
    arguments
        filename char
        options.Version char = 'auto'
        options.Encoding char = 'UTF-8'
    end
    
    % Detect version if auto
    if strcmp(options.Version, 'auto')
        version = detectVersion(filename);
    else
        version = options.Version;
    end
    
    % Handle different versions
    switch version
        case 'v1'
            data = readV1Format(filename);
        case 'v2'
            data = readV2Format(filename);
        otherwise
            error('Unsupported version: %s', version);
    end
end
```

### How to Add Metadata Support

```matlab
function data = read(filename)
    % Read your data format
    rawData = readYourFormat(filename);
    
    % Add file metadata
    fileInfo = dir(filename);
    data.metadata.filename = filename;
    data.metadata.fileSize = fileInfo.bytes;
    data.metadata.dateModified = fileInfo.datenum;
    data.metadata.loadedAt = datetime('now');
    
    % Add format-specific metadata
    data.metadata.formatVersion = detectFormatVersion(rawData);
    data.metadata.checksum = calculateChecksum(rawData);
    
    data.content = rawData;
end
```

### How to Share Your FileAdapter

#### Method 1: File Exchange Package
1. Create a toolbox package including your `+AdapterName` directory
2. Add installation instructions
3. Upload to MATLAB File Exchange

#### Method 2: GitHub Repository
1. Create repository with your adapter directory
2. Add README with installation instructions
3. Include example files and tests

Repository structure:
```
MyFormatAdapter/
├── README.md
├── +MyFormat/
│   ├── fileadapter.json
│   ├── read.m
│   └── write.m
├── examples/
│   ├── sample_data.myformat
│   └── basic_usage.m
└── tests/
    └── test_MyFormat.m
```

---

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

## Explanation

### FileAdapter Architecture

FileAdapters use a plugin architecture where each adapter is a self-contained package that nansen discovers automatically. This design provides:

**Modularity**: Each file format is handled independently
**Extensibility**: New formats can be added without modifying core nansen code  
**Discoverability**: Adapters are found automatically based on directory structure
**Consistency**: All adapters provide the same interface

### Discovery Mechanism

nansen discovers FileAdapters by scanning for directories matching the pattern `+AdapterName/` that contain a `fileadapter.json` configuration file. The presence of `read.m`, `write.m`, and `view.m` files is detected automatically.

### Cross-Language Support

FileAdapters use JSON configuration files that can be read by multiple languages, enabling a `nansen_python` package to use the same adapter ecosystem. The configuration format is language-agnostic while the implementation functions are language-specific.

### Function vs Class-Based Adapters

**Function-based adapters** (recommended) use simple MATLAB functions and are easier to create and maintain. They're suitable for most file formats.

**Class-based adapters** are used for complex formats requiring state management, caching, or advanced features. They inherit from `nansen.dataio.FileAdapter`.

The discovery system automatically detects which approach an adapter uses based on the directory structure.