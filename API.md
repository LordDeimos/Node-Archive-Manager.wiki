# API

### Content(string: archivePath, function: callback)
```js
ArchiveManager.Content('path/to/archive',function(error,files){
    if(error){
        console.error(error);
        return;
    }
    //Use of files array
});
```

### GetInfo(string: internalPath, string: archivePath, function: callback)
```js
ArchiveManager.GetInfo('path/in/archive','path/to/archive', function(error,info){
    //info: {string: name, number: size, boolean: directory}
});
```

### Create(array: newFiles, string: outputPath, function: callback)
```js
ArchiveManager.Create(['path/to/file/1','path/to/file/2',...],'path/to/archive', function(error,outcome){
    //outcome: true if the creation was successful (usually true, if there was no errors)
});
```

### Append(array: newFiles, string archivePath, function: callback)
*NOTE: In-Place edits are currently not supported by libarchive, so this will be very slow for large archives.*
```js
ArchiveManager.Append(['path/to/file/1','path/to/file/2',...],'path/to/archive', function(error,outcome){
    //outcome: true if the appending was successful (usually true, if there was no errors)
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
