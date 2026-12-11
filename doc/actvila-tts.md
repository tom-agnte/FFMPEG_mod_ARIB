# アクトビラ VODの実験用TTS

`-mpegts_tts_mode 1` を指定すると、MPEG-2 TSの各188バイトパケットの前に
27 MHzの32ビットカウンターをビッグエンディアンで付加します。`.tts` で終わる
ファイル名では自動で有効になります。`-muxrate` には4バイトの付加分を除いた
TSの固定ビットレートを指定してください。

パケット形式は `doc/ARIB/6-STD-B24v6_4-2p3-1-E1.pdf` の8.1.4節と
`doc/IPTV Forum/VOD12.pdf` の6.2.3節を参照しています。
以下は映像・音声を2ストリーム含むローカル実験用ファイルの作成例です。
当時のVODサービス全体の再現には、再生制御メタファイル、配信プロトコル、
DRMの検証も必要です。

## 準拠エンコーダーの出力との比較

`Sample_data` の2本は準拠エンコーダーで生成した188バイトTSです。両方で
PCRとTSパケット位置から求めたレートは4,705,920 bit/sでした。
`-mpegts_actvila sd` または `-mpegts_actvila hd` を指定すると、このTSレートと
以下の多重化設定を使用します。

| 項目 | 参照サンプル | アクトビラ出力モード |
| --- | --- | --- |
| PAT | PID 0、バージョン1。248パケット間隔（約79.26 ms）。HDで1回249パケット | 最初のTSパケットから248パケットごと |
| PMT | PID 0x01e0、バージョン0。216パケット間隔（約69.03 ms）。両サンプルで1回217パケット | 2番目のTSパケットから216パケットごと |
| 映像 | PID 0x0810、ES記述子なし。両サンプルともH.264（0x1b） | ES記述子なし。SDはMPEG-2（0x02）、HDはH.264（0x1b） |
| 音声 | PID 0x0814、ADTS AAC（0x0f）。ISO 639記述子（0x0a、SDはjpn、HDはeng、audio_typeは0）とAAC記述子（`7c 02 52 00`） | 同じ記述子構成。有効な言語メタデータがあれば使用 |
| PCR | PID 0x0810。すべての映像PES先頭と間隔が長い箇所に付加。冒頭の周期的な区間はSDで約16.68 ms、HDで約33.37 ms。最大約79.58 ms | 最初にPCR専用パケットを送出し、すべての映像PES先頭と、約79 ms空く箇所に付加。SDは1フィールド後にも補間 |
| PID構成 | PAT、PMT、映像、音声、NULL | 同じ5種 |

PCRのパケット位置や間隔は映像の符号化結果とPESの配置に依存します。
SDの参照H.264は1フィールドにつき1 PESですが、下記のMPEG-2エンコード例では
1フレームにつき1 PESになります。この違いを補うため、SDモードでは、次の
映像PESまでに1フィールド（450,450クロック）経過したときにPCRを追加します。
ビットレートとGOPは実験用の設定です。

下記の手順で生成した約10秒のTTSでは、PATは248パケット間隔、PMTは
216パケット間隔でした。HDのPATとPMTはセクション全体が参照と一致しました。
SDのPMTは映像のstream_typeと、それに伴うCRCのみが異なりました。
すべての映像PES先頭でPCRを確認しました。PCR間隔の平均／最大は、SDが
17.02／66.48 ms（参照17.70／79.58 ms）、HDが30.97／79.26 ms
（参照31.47／79.58 ms）でした。

## アクトビラ ビデオ向け SD MPEG-2

リポジトリのSDサンプルは720×480のH.264なので、映像をMPEG-2 Main Profileに
変換し、48 kHzステレオのAAC音声をコピーします。ビットレートとGOP長は実験用の設定値です。

```sh
ffmpeg -i Sample_data/big_buck_bunny_1080p_h264_SD_Actvilla_1500kbps_old.ts -map 0:v:0 -map 0:a:0 \
  -c:v mpeg2video -profile:v main -pix_fmt yuv420p -flags +ilme+ildct \
  -b:v 3M -maxrate 4M -bufsize 1835008 -g 15 -bf 2 -c:a copy \
  -mpegts_actvila sd -f mpegts actvila-video-sd.tts
```

## アクトビラ ビデオ・フル向け HD H.264

リポジトリのHDサンプルは1440×1080のH.264 High Profileです。
映像・音声をコピーします。`+noparse+nofillin` で入力TSのPES境界を維持し、
フィールドごとに分割されるのを防ぎます。この入力オプションは参照TSの
コピー用です。

```sh
ffmpeg -fflags +noparse+nofillin -i Sample_data/big_buck_bunny_1080p_h264_HD_Actvila_3000kbps.ts \
  -map 0:v:0 -map 0:a:0 \
  -c copy -copyinkf -mpegts_actvila hd -f mpegts actvila-video-full-hd.tts
```

別の素材からHD映像を再エンコードする場合は、`libx264` を有効にしたビルドを
使用できます。次は16:9のプログレッシブ素材を使う実験例です。

```sh
ffmpeg -i input.mp4 -map 0:v:0 -map 0:a:0 \
  -vf "scale=1440:1080,setsar=4/3,fps=30000/1001" -pix_fmt yuv420p \
  -c:v libx264 -profile:v high -level:v 4.0 -b:v 3M -maxrate 4M -bufsize 4M -g 30 \
  -c:a aac -profile:a aac_low -ar 48000 -ac 2 -b:a 192k \
  -mpegts_actvila hd -f mpegts actvila-video-full-hd.tts
```
