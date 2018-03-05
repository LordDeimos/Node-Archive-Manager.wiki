# API

### Content(string: archivePath, function: callback)
```js
ArchiveManager.Content('path/to/archive',function(error,files){
    if(error){
        console.error(error);
        return;
    }
    //files: array of objects in format : {string: name, number: size, boolean: directory}
});
```

### Create(array: newFiles, ?array: newData,  string: outputPath, function: callback)
```js
ArchiveManager.Create(['path/to/file/1','path/to/file/2',...],'path/to/archive', function(error,outcome){
    //outcome: true if the creation was successful (usually true, if there was no errors)
});
```
You can create a new archive using buffers as well
```js
ArchiveManager.Create(['name/of/file/1','name/of/file/2',...],[buffer_file_1, buffer_file_2,...], 'path/to/archive', function(error,outcome){
});
```

### Append(array: newFiles, ?array: newData, string archivePath, function: callback)
*NOTE: In-Place edits are currently not supported by libarchive, so this will be very slow for large archives.*
```js
ArchiveManager.Append(['path/to/file/1','path/to/file/2',...], 'path/to/archive', function(error,outcome){
    //outcome: true if the appending was successful (usually true, if there was no errors)
});
```
If you want to append a file from in memory, you can do so using:
```js
ArchiveManager.Append(['name/of/file/1','name/of/file/2',...], [buffer_file_1, buffer_file_2,...], 'path/to/archive', function(error,outcome){
});
```

### Extract(string: archivePath, string: outputPath, function: callback)
```js
ArchiveManager.Extract('path/to/archive', 'path/to/output', function(error,outcome){
    //outcome: true if the extraction was successful (usually true, if there was no errors)
});
```

### Read(string: internalPath, string: archivePath, function: callback)
```js
ArchiveManager.Read('path/in/archive','path/to/archive', function(error,data){
    //data: buffer containing the contents of the file
});
```

### Remove(array: fileNames, string: archivePath, function: callback)
```js
ArchiveManager.Remove(['name/of/file/1','name/of/file/2',...],'path/to/archive', function(error,outcome){
    //outcome: true if the extraction was successful (usually true, if there was no errors)
});
```
