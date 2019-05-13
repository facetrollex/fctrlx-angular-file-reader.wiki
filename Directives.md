## Available Directives
- `fileToBase64`
- `fileToArrBuf`
- `fileToText`

# Events and attributes.
- `files` - your model that will be converted.
- `type` - directives working only with type=file.
- `multiple` - if you input is multiple - you will get in response array of files, in other case it will be an object.
- `filesChange` - Event that calling when you select a file(s), example: `<input fileToText type="file" [(files)]="fileModelText" (filesChange)="onTextChanges($event)">`

# Response (_data accepted to [(files)])_)
```
{
   name: string;//file name
   size: number;//file size 
   type: string;//file type
   base64?: string;// base64 data
   text?: string;// text data
   arrBuf?: any;// array buffer data
 }
 ```