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
| 映像 | PID 0x0810、ES記述子なし。両サンプルともH.264（0x1b） | ES記述子なし。H.264（0x1b）。SDはMPEG-2（0x02）も選択可 |
| 音声 | PID 0x0814、ADTS AAC（0x0f）。ISO 639記述子（0x0a、SDはjpn、HDはeng、audio_typeは0）とAAC記述子（`7c 02 52 00`） | 同じ記述子構成。有効な言語メタデータがあれば使用 |
| PCR | PID 0x0810。すべての映像PES先頭と間隔が長い箇所に付加。冒頭の周期的な区間はSDで約16.68 ms、HDで約33.37 ms。最大約79.58 ms | 最初にPCR専用パケットを送出し、すべての映像PES先頭と、約79 ms空く箇所に付加。SDは1フィールド後にも補間 |
| PID構成 | PAT、PMT、映像、音声、NULL | 同じ5種 |
| PESの `data_alignment_indicator` | 映像・音声とも1 | 映像・音声とも1 |
| TSの `random_access_indicator` | 最初の映像PES先頭だけ。PAT、PMT、PCR専用パケットに続く4番目 | 最初の映像PESがランダムアクセス可能なときに、その先頭だけに付加 |
| AACのPES | 1 ADTSフレームにつき1 PES | 1 ADTSフレームにつき1 PES。48 kHzでは通常21.333 msごとにPTSを付加 |

音声は参照と同じくPTSの最大500 ms前から送出できるようにし、PESヘッダー込みの待機データが
3,584バイトに収まるときに送出します。512バイトのトランスポートバッファも
2 Mbit/sの取り出し速度で追跡し、上限に収まる枠で音声TSパケットを送出します。
音声のPTSまでに送出できない場合はエラーにします。
終了時はPAT・PMTを維持したまま、最後の提示時刻付近までPCRを送出します。

下記の再エンコード例をTSパケット単位で検証した結果です。主バッファは
PESヘッダーを含む全音声ペイロードをTS到着時点で計上する保守的な上限見積もりです。

| 項目 | 参照SD / HD | 生成SD / HD |
| --- | --- | --- |
| 1 PES当たりのAACフレーム数 | 1 / 1 | 1 / 1 |
| トランスポートバッファの推定ピーク | 460.6 / 460.6 B | 488.8 / 488.8 B |
| 主バッファの保守的な推定ピーク | 3,367 / 3,367 B | 3,582 / 3,582 B |
| 音声の送出開始からPTSまで（最小 / 平均 / 最大） | 124.3 / 148.3 / 500.0 ms（HD） | 106.4 / 133.2 / 500.0 ms（HD） |
| 最終PCR − 最終音声PTS | −56.364 / −30.796 ms | +0.240 / +0.240 ms |

PCRのパケット位置や間隔は映像の符号化結果とPESの配置に依存します。
SDの参照H.264は1フィールドにつき1 PESですが、下記のSDエンコード例では
1フレームにつき1 PESになります。この違いを補うため、SDモードでは、次の
映像PESまでに1フィールド（450,450クロック）経過したときにPCRを追加します。
ビットレートとGOPは実験用の設定です。

SD MPEG-2の映像PESは、DTSの最大300 ms前から送出します。最初の映像PESの
先頭パケットは、参照と同じ4番目に配置します。各映像PESは送出開始時に
全ペイロード分のVBV容量を確保し、DTSで解放します。容量はMPEG-2の
シーケンスヘッダーから取得します。

PCRからTSバイトの到着時刻を復元した映像T-STD検証では、SDの多重化
バッファは20 / 10,000 B、ESバッファは161,306 / 229,376 Bでした。
最後のTSパケット到着から映像DTSまでの最小余裕は214.231 msでした。
両バッファとも超過・不足はありませんでした。

H.264は、多重化バッファとESバッファの合計滞留量のピークがSDで377,393 B、
HDで350,951 Bでした。最後のTSパケット到着から映像DTSまでの最小余裕は
SDで545.4 ms、HDで456.8 msでした。

## エンコード時のフラグ

以下の手順には、`--enable-gpl --enable-nonfree --enable-libx264 --enable-libfdk-aac`
で構成したFFmpegが必要です。SDのMPEG-2だけを作る場合はlibx264を省略できます。
libx264とlibfdk-aacを同時に有効にしたビルドは再配布できません。

- `-arib_avc 1` は固定フレームレート、NAL HRD、picture timing SEIとAUDを
  有効にします。High Profile、30000/1001 fps、`-maxrate` と `-bufsize` を指定します。
  PPSを全ピクチャに付け、ユーザーデータSEIを除き、Bピクチャを参照に使いません。
  そのためクローズドキャプションなどのユーザーデータは出力されません。
  参照はARIB STD-B32第1部 付属2 §3.6.3、§3.7およびVUIの運用表です。
- `-arib_adts 1` はlibfdk-aacでCRC付きMPEG-2 AAC-LC ADTSを生成します。
  アクトビラ出力モードは、CRCなしや `adts_buffer_fullness=0x7FF` の
  ADTSフレームを拒否します。参照はARIB STD-B32第2部 §5.2.2です。

## アクトビラ ビデオ向け SD H.264

`-mpegts_actvila sd` はH.264とMPEG-2の両方を受け付けます。720×480、
ボトムフィールド先行のSDサンプルを、参照と同じ24フレームGOP、最大3 Mbit/sの
H.264に再エンコードします。

```sh
ffmpeg -i Sample_data/big_buck_bunny_1080p_h264_SD_Actvilla_1500kbps_old.ts -map 0:v:0 -map 0:a:0 \
  -c:v libx264 -profile:v high -level:v 3.0 -arib_avc 1 \
  -r 30000/1001 -pix_fmt yuv420p -bf 1 -b_strategy 0 -sc_threshold 0 \
  -x264-params bff=1:weightp=0:weightb=0:ref=3 \
  -b:v 3M -maxrate 3M -bufsize 3M -g 24 \
  -c:a libfdk_aac -arib_adts 1 -ar 48000 -ac 2 -b:a 192k \
  -mpegts_actvila sd -f mpegts actvila-video-sd-h264.tts
```

参照サンプルは全ピクチャがフィールド構造、open GOPです。libx264は
フィールドピクチャを出力できないため、この例はMBAFFのフレーム構造、
closed GOPになります。

## アクトビラ ビデオ向け SD MPEG-2

SDサンプルの映像をMPEG-2 Main Profileに変換し、48 kHzステレオのAAC音声もエンコードします。

```sh
ffmpeg -i Sample_data/big_buck_bunny_1080p_h264_SD_Actvilla_1500kbps_old.ts -map 0:v:0 -map 0:a:0 \
  -c:v mpeg2video -profile:v main -pix_fmt yuv420p -flags +ilme+ildct \
  -b:v 3M -maxrate 4M -bufsize 1835008 -g 15 -bf 2 \
  -c:a libfdk_aac -arib_adts 1 -ar 48000 -ac 2 -b:a 192k \
  -mpegts_actvila sd -f mpegts actvila-video-sd.tts
```

## アクトビラ ビデオ・フル向け HD H.264

1440×1080、29.97フレーム/秒、トップフィールド先行のHDサンプルを
H.264とAACに再エンコードします。

```sh
ffmpeg -i Sample_data/big_buck_bunny_1080p_h264_HD_Actvila_3000kbps.ts -map 0:v:0 -map 0:a:0 \
  -c:v libx264 -profile:v high -level:v 4.0 -arib_avc 1 \
  -r 30000/1001 -pix_fmt yuv420p -bf 2 -b_strategy 0 -sc_threshold 0 \
  -x264-params tff=1:weightp=0:weightb=0:ref=3 \
  -b:v 3M -maxrate 3M -bufsize 3M -g 15 \
  -c:a libfdk_aac -arib_adts 1 -ar 48000 -ac 2 -b:a 192k \
  -mpegts_actvila hd -f mpegts actvila-video-full-hd.tts
```

既存の準拠サンプルをコピーする場合は、`+noparse+nofillin` で
元のPES境界を維持できます。

```sh
ffmpeg -fflags +noparse+nofillin -i Sample_data/big_buck_bunny_1080p_h264_HD_Actvila_3000kbps.ts \
  -map 0:v:0 -map 0:a:0 -c copy -copyinkf \
  -mpegts_actvila hd -f mpegts actvila-video-full-hd-copy.tts
```

SDサンプルも、入力ファイルを替えて `-mpegts_actvila sd` を指定すれば同様にコピーできます。
