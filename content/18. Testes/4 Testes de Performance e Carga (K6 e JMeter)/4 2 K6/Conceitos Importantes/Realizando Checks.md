```jsx
import http from 'k6/http';
import { check }  from 'k6';
export const options = {
    vus: 1,
    duration: '3s'
}
export default function () {
    const res = http.get('http://test.k6.io/')
    check(res, {
        'status code é 200': (r) => r.status === 200
    });
}
```
![[1. Engenharia de Software/attachments/c9a54b79-b750-4c9b-b8c5-61986820d9c9/Attachments/image.png|image.png]]