![[1. Engenharia de Software/attachments/9f6b4446-9888-49f2-b1e1-816cd3282098/Attachments/image.png|image.png]]
```jsx
import http from 'k6/http';
import { Counter} from 'k6/metrics';
import { Gauge } from 'k6/metrics';
import { Rate } from 'k6/metrics';
import { Trend } from 'k6/metrics';
export const options = {
    vus: 1,
    duration: '3s'
}
const chamadas = new Counter('quantidade_de_chamadas');
const myGauge = new Gauge('Tempo_bloqueado');
const myRate = new Rate('taxa_req_200');
const myTrend = new Trend('taxa_de_espera');
export default function () {
    const req = http.get('http://test.k6.io/');
    //contador
    chamadas.add(1);
    //medidor
    myGauge.add(req.timings.blocked);
    //taxa
    myRate.add(req.status === 200);
    //tendencia
    myTrend.add(req.timings.waiting);
}
```
https://k6.io/docs/using-k6/metrics/reference/
  
![[1. Engenharia de Software/attachments/5d0d15de-077c-4008-9d7d-97a4d2342c3e/Attachments/image.png|image.png]]