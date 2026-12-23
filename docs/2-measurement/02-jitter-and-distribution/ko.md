# 지터, 손실, 그리고 분포의 형태

## 평균만으로는 부족한 이유

평균 왕복 시간(round-trip time)은 일반적인 지연이 어느 정도인지 알려줄 뿐, 링크가 안정적인지는 전혀 알려주지 않습니다. 두 링크의 평균이 똑같이 5 ms여도 체감은 완전히 다를 수 있습니다. 하나는 모든 패킷을 5 ms에 전달하고, 다른 하나는 1 ms와 9 ms를 오갈 수 있기 때문입니다.

둘을 구분해 주는 수치가 지터(jitter), 즉 가장 빠른 패킷과 가장 느린 패킷의 차이입니다. 셸, 음성 통화, 게임, SSH 터미널 같은 대화형 작업에서는 지터가 지연 시간보다 더 나쁜 경우가 많습니다. 애플리케이션은 평균값이 아니라 변화에 반응하기 때문입니다.

## 프로브별 편차

가장 느린 여섯 개 위치의 최솟값, 평균값, 최댓값입니다.

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

대역이 넓으면 패킷이 손실되거나 큐에 쌓이는 경로라는 뜻입니다. 늦게 도착한 패킷이 늦은 것은 거리가 늘어나서가 아니라 버퍼에 머물렀기 때문입니다. 대역이 좁으면 깨끗한 경로입니다.

## 분포

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

분포의 형태에는 평균이 지워 버리는 정보가 담겨 있습니다. 응답한 프로브 17개 중 11개가 2 ms 이하이고 4개는 1 ms 미만이므로, 전체 프로브의 절반 이상이 2 ms 안에 들어옵니다. 분포는 고르게 퍼져 있지 않고 오른쪽으로 치우쳐 있으며, 저지연 구간에 조밀하게 몰려 있고 꼬리는 얇습니다. 그리고 8 ms를 넘는 프로브는 두 개뿐인데, 둘 다 북미에 있습니다(Buffalo 12.1 ms, Spokane 8.4 ms). 이 꼬리는 인터넷이 느려서가 아니라 특정 네트워크 두 곳 때문입니다.

## 어느 차트에도 없는 프로브

프로브 하나는 패킷 손실이 100%였습니다. 위의 평균에서는 제외되었지만, 이번 측정에서 가장 흥미로운 데이터 포인트입니다.

조용한 손실(silent loss)은 평균이 구조적으로 볼 수 없는 장애 유형입니다. 다운된 호스트는 연결을 거부하며 어디에서나 0으로 나타납니다. 패킷을 조용히 버리는 호스트는 평균으로 보면 멀쩡해 보입니다. 수치를 약간 높이는 데 그치거나, 이번처럼 아예 응답하지 않아 아무것도 보태지 않습니다. `avg`만 추적해서는 그 차이를 영영 알 수 없습니다.

그래서 Globalping은 `stats.avg`와 함께 `stats.loss`를 반환하며, 제대로 된 도달성 측정이라면 손실을 평균에 섞지 않고 별도의 시계열로 관리합니다.

## 지연 시간이 가장 낮은 프로브

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## 운영자는 이것을 어떻게 활용하는가

평균이 높고 대역이 좁다면 경로가 길지만 깨끗하다는 뜻이며, 해법은 다른 경로, 즉 다른 사업자나 다른 PoP입니다. 평균이 낮고 대역이 넓다면 경로는 짧지만 혼잡하다는 뜻이며, 해법은 라우팅이 아니라 용량입니다. 손실이 100%인 프로브는 성능 문제가 아니라 도달성 문제이므로 다른 대기열에서 처리해야 합니다.

## 주의 사항

측정은 2026-10-29에 한 번 수행했습니다. 혼잡은 시간대에 따라 달라지는데, 이번 측정은 하루 중 한 시점의 결과입니다. 구간 경계(`<1`, `1–2`, `2–4`, `4–8`, `>=8` ms)는 데이터가 정해 준 것이 아니라 저희가 선택한 값입니다. 프로브가 더 많다면 관측된 분위수를 기준으로 구간을 나눠야 합니다. 또한 손실 100% 프로브는 단 한 번의 관측이므로 실제 장애일 수도, 프로브 쪽 문제일 수도, ICMP 필터링일 수도 있습니다.

> 재현 방법: 이전 페이지와 동일한 측정을 사용합니다. `results[].result.stats.avg`를 구간별로 묶고, 패킷 손실률은 `results[].result.stats.loss`에서 확인합니다.
