![[1. Engenharia de Software/attachments/03e4252c-39f2-4f3b-a9ec-f3766f6a4cae/Attachments/image.png|image.png]]
```jsx
import http from 'k6/http';
import { check }  from 'k6';
export const options = {
    vus: 1,
    duration: '3s',
    thresholds: {
        http_req_failed: ['rate < 0.01'],
        http_req_duration: [{threshold: 'p(95) < 200', abortOnFail: true}],
        checks: ['rate > 0.99']
    }
}
export default function () {
    const res = http.get('http://test.k6.io/')
    check(res, {
        'status code é 200': (r) => r.status === 201
    });
}
```
![[1. Engenharia de Software/attachments/7041f8ae-75f5-4a57-a4d6-a4ee8b839cba/Attachments/image.png|image.png]]