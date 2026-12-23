# ジッター、ロス、そして分布の形

## 平均だけでは足りない理由

平均ラウンドトリップ時間から分かるのは典型的な遅延であって、回線が安定しているかどうかは一切分かりません。2 本の回線がどちらも平均 5 ms でも、使い心地がまったく違うことがあります。一方はすべてのパケットを 5 ms で届け、もう一方は 1 ms と 9 ms を行ったり来たりする、という具合です。

両者を区別する数値がジッター、つまり最も速いパケットと最も遅いパケットの開きです。シェル、音声通話、ゲーム、SSH 越しのターミナルといった対話的な用途では、多くの場合ジッターはレイテンシより厄介です。アプリケーションが反応するのは平均ではなく変化だからです。

## プローブごとのばらつき

最も遅い 6 拠点の最小値、平均値、最大値です。

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

帯の幅が広ければ、その経路はパケットを落としているか、キューに溜めています。遅れて届くパケットが遅いのは、距離が伸びたからではなく、バッファで待たされたからです。帯の幅が狭ければ、きれいな経路です。

## 分布

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

分布の形は、平均が消し去ってしまう情報を伝えてくれます。応答した 17 プローブのうち 11 は 2 ms 以下、4 は 1 ms 未満で、全プローブの半数以上が 2 ms 以内に収まっています。分布は均等に広がっておらず右に裾を引いた形で、低レイテンシの密なかたまりと薄いテールがあります。しかも 8 ms を超えるプローブは 2 つだけで、どちらも北米です（Buffalo が 12.1 ms、Spokane が 8.4 ms）。テールの正体は特定の 2 つのネットワークであり、インターネット全体が遅いわけではありません。

## どのグラフにも現れないプローブ

あるプローブはパケットロスが 100% でした。上の平均値からは除外されていますが、今回の測定で最も興味深いデータポイントです。

サイレントロスは、平均値では構造的に捉えられない障害モードです。ダウンしているホストは接続を拒否するので、どこを見てもゼロとして現れます。一方、パケットを黙って落とすホストは、平均値の上では問題なく見えます。少し高めの数値が混じる程度か、今回のように一度も応答しなければ、何ひとつ数値に反映されません。`avg` しか追っていなければ、この違いには決して気づけません。

だからこそ Globalping は `stats.avg` と並べて `stats.loss` を返すのであり、まともな到達性測定であれば、ロスを平均値に埋もれさせず、独立した系列として扱います。

## レイテンシが最も低いプローブ

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## 運用者はこれをどう活かすか

平均が高く帯が狭いなら、経路は長いもののきれいなので、対処は別の経路、つまり別のプロバイダーや別の PoP を使うことです。平均が低く帯が広いなら、経路は短いものの混雑しているので、対処はルーティングではなくキャパシティです。ロス 100% のプローブは、そもそも性能の問題ではなく到達性の問題であり、別のキューで扱うべきものです。

## 注意点

測定は 1 回のみで、日付は 2026-10-29 です。輻輳は時間帯に左右されますが、これは 1 日のうちの一時点にすぎません。階級の区切り（`<1`、`1–2`、`2–4`、`4–8`、`>=8` ms）はデータから必然的に決まるものではなく、こちらで選んだものです。プローブ数がもっと多ければ、階級は観測された分位点から決めるべきです。また、ロス 100% のプローブは 1 回きりの観測であり、実際の障害かもしれませんし、プローブ側の問題や ICMP フィルタリングかもしれません。

> 再現方法: 前のページと同じ測定を使い、`results[].result.stats.avg` を階級に分け、パケットロス率は `results[].result.stats.loss` を参照してください。
