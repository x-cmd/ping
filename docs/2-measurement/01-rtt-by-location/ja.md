# プローブ別のラウンドトリップ時間

## 計測内容

18 台のプローブから `1.1.1.1` に各 4 パケットを送り、遅い順に並べました。

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## 1.1.1.1 が特殊な対象である理由

`1.1.1.1` は **anycast** です。同じアドレスがグローバルネットワーク上の数百の拠点から広告されており、ルーティングシステムは、あなたのネットワークが最初に到達する広告先へトラフィックを誘導します。「そのサーバー」と呼べる単一の実体はありません。応答する Cloudflare の拠点は、あなたのプロバイダーからたまたま最も近い拠点です。

つまり、このグラフが測っているのはサーバーまでの距離ではありません。各プローブのネットワークから見た、最寄りの Cloudflare 拠点までの距離です。宛先は同じでも、応答する相手は同じではありません。

## グラフの読み方

下限は約 1 ms で、多くの地点がここに張り付いています。東京（Oracle）、シンガポール（LeaseWeb）、フランクフルト、サンパウロ、カンザスシティ、モントリオール、ラゴスはいずれもおよそ 1 ミリ秒で応答します。これは実質的に、Cloudflare と peering しているネットワーク上で、その拠点からおよそ 100 キロメートル以内にいることを意味します。光ファイバー中の光は 1 ミリ秒あたり約 200 km 進むため、往復 1 ms は片道約 100 km の経路に相当します。

12.1 ms のバッファロー（HostPapa）は外れ値で、東京の 10 倍近くあります。これは、単一拠点からの計測では見えない類いの問題です。フランクフルトから見ればサービスは完璧で、バッファローから見れば壊れているように映り、しかもその両方が同じ瞬間に成り立っています。

地理でも説明はつきません。ファルケンシュタインとニュルンベルク（Hetzner、netcup）は 4〜6 ms なのに、数百キロメートル離れたフランクフルトは 1 ms を切っています。距離で数値が決まるなら、このドイツの 3 都市は同じような値に固まるはずです。そうならないのは、差を生んでいるのが peering だからです。どのネットワークがどこへの直接経路を持ち、どのネットワークが他社のバックボーン経由でトラフィックを渡さなければならないか、という違いです。

ここから得られる実践的な教訓があります。ユーザーからサービスまでの距離は、地理上の事実ではありません。ネットワーク上の事実であり、ユーザーの目に触れることのない取り決めによって決まります。レイテンシの表は、そうした取り決めの地図なのです。

## 計測される側にとっての意味

バッファローのようなネットワークにいる場合、手元でいくらチューニングしても効果はありません。経路そのものが長く、直せるのはその経路を管理している側だけです。東京のようなネットワークにいるなら、サービスは実質的に目と鼻の先にあり、性能が悪化したとしても原因はグローバルではなくローカルにあります。そして中間的なネットワークにいるなら、気になってくるのは、この宛先に対してプロバイダーの upstream がどこなのか、そしてそれがプロバイダーの持つ最短経路なのか、という点です。グラフはその答えを教えてくれませんが、問いを立てるきっかけにはなります。

## 注意点

4 パケット、ある一時点の計測です。順位は安定していますが、個々の数値は実行のたびに数百マイクロ秒程度変動します。また、プローブの設置場所は顧客の所在とは異なります。Oracle のデータセンターにあるプローブは、同じ ISP を使う家庭ユーザーと同じではありません。さらに、この計測は ICMP によるものです。多くのネットワークは ICMP の優先度を TCP より下げているため、絶対値はアプリケーションが体感するレイテンシとしてではなく、相互の比較として読むのが適切です。

> 再現方法：`{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}` を指定して `POST https://api.globalping.io/v1/measurements` を実行し、続いて `GET /v1/measurements/{id}` をポーリングして、`results[].probe.location` ごとの `results[].result.stats.avg` を取得します。
