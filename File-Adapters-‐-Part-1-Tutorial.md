# Overview

FileAdapters provide a unified interface for reading and writing different file formats in NANSEN. They automatically handle format detection and provide consistent `nansen.load()` and `nansen.save()` functions regardless of the underlying file type.

---

# Getting Started with FileAdapters

## Loading Your First File
> [!WARNING]
`nansen.load` is not implemented yet

```matlab
% Load any supported file format
data = nansen.load('mydata.roi');

% Check what's in your data
disp(data)
```
> [!NOTE] 
> In this example 'mydata.roi' has already been mapped to a File Adapter (specified in JSON XXXX). 
> For new files, we can select the File Adapter or create a new one (see Creating Your First FileAdapter)

## Working with Specific Adapters
> [!WARNING]
`nansen.dataio.getFileAdapter` is not implemented yet

```matlab
% Create a specific file adapter for more control
adapter = nansen.dataio.getFileAdapter('data.roi');
data = adapter.load();

% Check adapter capabilities
if adapter.canWrite()
    adapter.save(modifiedData);
end
```

# Creating Your First FileAdapter

This tutorial walks you through creating a custom FileAdapter for a simple CSV-like format with JSON metadata.

## Example File Format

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

## Step 1: Register the Adapter Interactively

```matlab
% Open the interactive registration dialog
nansen.dataio.registerInteractive();
```

This opens a dialog where you fill in:
- **Name**: MyFormat
- **Extensions**: myformat
- **Data Type**: TimeSeriesData  
- **Description**: JSON format with metadata and numeric data

## Step 2: Implement the Read Function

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

## Step 3: Test Your Adapter

```matlab
% Test with the example file
data = nansen.load('example_data.myformat');

% Verify the structure
disp(data.metadata)
plot(data.time, data.channels.voltage)
```

## Step 4: Add Write Support (Optional)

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

# Saving Data
```matlab
% Save data in any supported format
nansen.save('output.mat', data);

% Save in a different format
nansen.save('output.json', data);
```