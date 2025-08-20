> [!CAUTION]
> Work in progress - not functional yet

A **FileAdapter** is a plugin that defines how NANSEN reads and writes a specific file format. FileAdapters let you load and save data from different formats using simple, consistent commands—`nansen.load()` and `nansen.save()`—no matter which file type you’re working with. An internal registry matches each file to the appropriate adapter automatically. 
FileAdapters are easily extensible: users can add support for new formats and share them with others.

## Getting started with file adapters

### Loading your first file

```matlab
% Load a supported file format
exampleFilePath = nansen.getExampleFile('data.example');
data = nansen.load(exampleFilePath);

% Check what's in your data
disp(data)
```
> [!NOTE] 
> In this example 'mydata.roi' has already been mapped to a File Adapter (specified in JSON XXXX). 
> For new files, we can select the File Adapter or create a new one (see Creating Your First FileAdapter)

### Working with specific adapters
```matlab
% Use a specific file adapter for more control
data = nansen.load('mydata.roi', 'FileAdapter', mynamespace.myCustomRoiFileAdapter);
```

## Creating your first file adapter

This tutorial walks you through creating a custom FileAdapter for a simple CSV-like format with JSON metadata.

### Example file format

Let's create an adapter for files with this structure:

`example_data.myformat`
```json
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

### Step 1: Register the adapter interactively
> [!WARNING]
> `nansen.ui.createFileAdapter` currently exists under a different name

```matlab
% Open the interactive registration dialog
nansen.ui.createFileAdapter();
```

This opens a dialog where you fill in:
- **Name**: MyFormat
- **File Extensions**: myformat
- **Data Type**: TimeSeriesData (MATLAB class of returned data)
- **Description**: JSON format with metadata and numeric data

### Step 2: Implement the read function

> [!WARNING]
> Currently a file adapter is only implemented via classes. function + json implementation is under development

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

### Step 3: Test your adapter

```matlab
% Test with the example file
data = nansen.load('example_data.myformat');

% Verify the structure
disp(data.metadata)
plot(data.time, data.channels.voltage)
```

### Step 4: Add Write Support (Optional)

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

## Saving data
```matlab
% Save data in any supported format
nansen.save('output.mat', data);

% Save in a different format
nansen.save('output.json', data);
```
