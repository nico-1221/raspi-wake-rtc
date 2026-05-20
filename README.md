# raspi-wake-rtc

Raspberry Pi 5 の内蔵 RTC を使って、屋外重機搭載機の定時自動起動・シャットダウンを実現するスクリプトです。

## 背景

重機搭載のラズパイはシガーソケット → ポータブル電源 → ラズパイという経路で給電されており、ポータブル電源からラズパイへは USB-C で接続されています。重機のエンジンがオンの間はシガーソケットからポータブル電源へ充電されますが、ラズパイが起動中はポータブル電源の電力が消費される構成です。ラズパイを24時間稼働させると消費電力が充電電力を上回りポータブル電源が枯渇するため、操業時間のみ稼働する仕組みが必要でした。

## 動作の仕組み

Pi 5 には PMIC と RTC が標準搭載されており、シャットダウン中も極小電力で待機します。`/sys/class/rtc/rtc0/wakealarm` に UNIX タイムスタンプを書き込むことで、指定時刻に自動起動できます。

**wakealarm はワンショット（一度起動すると消去）** のため、起動のたびに次回アラームを再設定する必要があります。本スクリプトは systemd サービスとして起動時に自動実行され、この再設定を担います。

### 起動トリガー（ハードウェア仕様）

Pi 5 のシャットダウン中に起動が発生するトリガーは以下の3種類です。

| トリガー | 説明 |
|---------|------|
| RTCタイマー | `wakealarm` に設定した時刻になると自動起動。**ワンショット動作のため、起動後はアラームが消去される。** 継続的に自動起動させるには毎回再設定が必要 |
| 通電（再給電） | USB 給電が完全に途絶えた後、再度電気が流れた瞬間に即座に起動。ポータブル電源の残量が切れた場合、エンジン再始動で充電は再開されるが USB ポートへの給電は復活しない。ポータブル電源の DC ボタンを押下することで USB ポートが再通電され、ラズパイが即座に起動する |
| 電源ボタン | タイマー待機中でも手動でいつでも起動可能。起動中にタイマー時刻を跨いでも強制再起動は発生しない |

### 通電起動（時間外）への対応

ポータブル電源の残量切れ後、充電されて DC ボタンを押下すると USB ポートが再通電され、タイマー時刻を待たず即座に起動します。このとき本スクリプトが現在時刻を判定し、操業時間外であれば翌朝の起動時刻をセットしてシャットダウンします（「二度寝」動作）。

### RTC 外部電池について

外部電池を接続することで、USB 給電が完全に途絶えた状態でも RTC の時刻とアラーム設定が保持されます。ネット圏外・通電直後でも時計がリセットされず、スクリプトの時刻判定が正確に機能します。

## 設定値

[set_wake.sh](set_wake.sh) の冒頭にある以下の変数で動作時間帯を調整します。デフォルト値は豊平の操業稼働時間をもとに決定しています。

| 変数 | 説明 | デフォルト値 |
|------|------|-------------|
| `START_TIME` | 操業開始・自動起動時刻 | `5:00` |
| `END_TIME` | 操業終了時刻 | `16:00` |
| `DEBUG_MARGIN_MIN` | 終了後のデバッグ猶予時間（分） | `2400` |

`END_TIME + DEBUG_MARGIN_MIN` の範囲内であれば「操業ウィンドウ内」とみなし、シャットダウンしません。

## セットアップ

### 1. スクリプトを配置

```bash
cp set_wake.sh ~/set_wake.sh
chmod +x ~/set_wake.sh
```

### 2. systemd サービスファイルを作成

```bash
sudo nano /etc/systemd/system/set-wake.service
```

以下の内容を貼り付けます。

```ini
[Unit]
Description=Set RTC Wake Alarm
After=network-online.target time-sync.target
Wants=network-online.target time-sync.target

[Service]
Type=oneshot
ExecStart=/home/evers/set_wake.sh

[Install]
WantedBy=multi-user.target
```

### 3. サービスを有効化

```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable set-wake.service
```

## デバッグ

### デバッグモード（シャットダウンを無効化）

`~/debug_mode` ファイルが存在する場合、時間外でもシャットダウンをスキップします。

```bash
# デバッグモード有効化
touch ~/debug_mode

# デバッグモード解除
rm ~/debug_mode
```

### 30 秒カウントダウン

操業時間外に起動した場合、シャットダウンの 30 秒前に以下のメッセージが表示されます。`Ctrl+C` でキャンセルするとそのまま作業を継続できます。

```
outside window → shutdown in 30 sec
```

### ログ確認

```bash
cat /home/evers/wake.log
```

出力例：

```
2026-05-20 17:26:30 ==== script start ====
2026-05-20 17:26:30 after window → set tomorrow 05:00
2026-05-20 17:26:30 wakealarm set to Thu 21 May 05:00:00 JST 2026
2026-05-20 17:26:30 DEBUG MODE → skip shutdown
```

### wakealarm の確認

```bash
cat /sys/class/rtc/rtc0/wakealarm
date -d @$(cat /sys/class/rtc/rtc0/wakealarm)
```
