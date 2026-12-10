![[1. Engenharia de Software/attachments/a804d0c9-5b30-4091-a740-617a2a6e7d04/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/5b2f0658-1424-4842-a0ab-c00d335c0cb3/Attachments/image.png|image.png]]
https://jslib.k6.io/
  
![[1. Engenharia de Software/attachments/ca9f0dbd-381d-4d03-b88b-4c42bf70ecec/Attachments/image.png|image.png]]
  
```jsx
//default
import http from 'k6/http';
//remoto
import { AWSConfig, S3Client } from 'https://jslib.k6.io/aws/0.4.0/s3.js';
//local
import runTest from './exemplo.js'
export default function() {
  let res = http.get("http://test.k6.io");
  sleep(1);
  check(res, {
      "status is 200": (r) => r.status === 200,
     });
}
```