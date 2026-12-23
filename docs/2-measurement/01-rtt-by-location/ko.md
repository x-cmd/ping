# 프로브별 왕복 시간

## 측정

`1.1.1.1`을 대상으로 18개 프로브에서 각각 4개의 패킷을 보냈으며, 느린 순서대로 정렬했습니다.

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## 1.1.1.1이 특별한 대상인 이유

`1.1.1.1`은 **anycast**입니다. 동일한 주소가 전 세계 네트워크의 수백 개 지점에서 광고되며, 라우팅 시스템은 여러분의 네트워크가 가장 먼저 닿는 광고 지점으로 트래픽을 보냅니다. 단 하나뿐인 "그 서버"는 없습니다. 어느 Cloudflare 지점이 응답하든, 그것은 여러분의 통신 사업자에게서 가장 가까운 지점일 뿐입니다.

따라서 이 차트는 특정 서버까지의 거리를 측정한 것이 아닙니다. 각 프로브의 네트워크를 통해 본, 가장 가까운 Cloudflare 지점까지의 거리를 측정한 것입니다. 대상은 고정되어 있지만 응답하는 곳은 그렇지 않습니다.

## 차트 읽기

하한선은 약 1 ms이며, 상당수 지역이 여기에 몰려 있습니다. 도쿄(Oracle), 싱가포르(LeaseWeb), 프랑크푸르트, 상파울루, 캔자스시티, 몬트리올, 라고스는 모두 약 1밀리초 만에 응답합니다. 이는 실질적으로 Cloudflare와 peering하는 네트워크에서 Cloudflare 지점으로부터 약 100킬로미터 이내에 있다는 뜻입니다. 광섬유 속의 빛은 1밀리초에 대략 200 km를 이동하므로, 1 ms의 왕복 시간은 편도 경로 약 100 km에 해당합니다.

12.1 ms를 기록한 버펄로(HostPapa)는 이상치로, 도쿄의 거의 열 배입니다. 단일 지점 측정으로는 볼 수 없는 문제가 바로 이런 모습입니다. 프랑크푸르트에서 보면 서비스는 흠잡을 데 없고, 버펄로에서 보면 고장 난 것처럼 보이는데, 둘 다 같은 순간에 사실입니다.

지리로도 설명되지 않습니다. 팔켄슈타인과 뉘른베르크(Hetzner, netcup)는 4~6 ms에 머무는 반면, 거기서 200킬로미터 남짓 떨어진 프랑크푸르트는 1 ms 미만입니다. 거리가 수치를 좌우한다면 이 독일의 세 도시는 비슷한 값에 모여 있어야 합니다. 하지만 그렇지 않으며, 이 차이를 만드는 것은 peering입니다. 어느 네트워크가 어디로 직접 경로를 가지고 있고, 어느 네트워크가 남의 백본을 거쳐 트래픽을 넘겨야 하느냐의 문제입니다.

이것이 실무적인 교훈입니다. 사용자에서 서비스까지의 거리는 지리에 관한 사실이 아닙니다. 네트워크에 관한 사실이며, 사용자는 결코 보지 못하는 계약에 의해 결정됩니다. 지연 시간 표는 그러한 계약들의 지도입니다.

## 측정 대상이 된 쪽에게 갖는 의미

버펄로와 같은 네트워크에 있다면, 로컬에서 아무리 튜닝해도 소용이 없습니다. 경로 자체가 길고, 이를 고치는 것은 그 경로를 통제하는 쪽의 몫입니다. 도쿄와 같은 네트워크에 있다면 서비스는 사실상 문 앞에 있으며, 어떤 성능 저하가 보이든 전 세계적 문제가 아니라 로컬 문제입니다. 그리고 중간 수준의 네트워크에 있다면, 흥미로운 질문은 이 목적지에 대해 여러분의 통신 사업자가 어떤 upstream을 사용하는지, 그것이 사업자가 가진 가장 짧은 경로인지가 됩니다. 차트가 답을 줄 수는 없지만, 질문을 던지게는 해 줍니다.

## 주의 사항

패킷 4개, 한 순간의 측정입니다. 순위는 안정적이지만, 개별 수치는 실행할 때마다 0.몇 밀리초씩 달라집니다. 프로브의 위치가 곧 고객의 위치인 것도 아닙니다. Oracle 데이터센터의 프로브는 같은 ISP를 쓰는 가정용 사용자와 다릅니다. 또한 이 측정은 ICMP를 사용하는데, 많은 네트워크가 ICMP의 우선순위를 TCP보다 낮게 두므로, 절댓값은 여러분의 애플리케이션이 겪을 지연 시간으로 받아들이기보다 서로 비교하는 용도로 읽는 것이 가장 좋습니다.

> 재현 방법: `{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}`를 담아 `POST https://api.globalping.io/v1/measurements`를 호출한 다음, `GET /v1/measurements/{id}`를 polling하여 `results[].probe.location`별로 `results[].result.stats.avg`를 가져옵니다.
