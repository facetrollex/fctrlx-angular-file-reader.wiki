## FileReaderPromiseLikeService
### Available methods:
- toBase64(file: File);
- toText(file: File);
- toArrBuf(file: File);

### Usage
```
import { FileReaderPromiseLikeService } from 'fctrlx-angular-file-reader';
...
 constructor(private promiseService: FileReaderPromiseLikeService) {}
...

convertFile($event) {
  const file = $event.target.files[0] ? $event.target.files[0] : false;
  if(file) {
    this.promiseService.toBase64(file).then((result) => {
      console.log('toBase64Promise', result);
    });
  }
}
```