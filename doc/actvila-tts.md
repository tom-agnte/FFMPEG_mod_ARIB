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

## アクトビラ ビデオ向け SD MPEG-2

リポジトリのSDサンプルは720×480のH.264なので、映像をMPEG-2 Main Profileに
変換し、48 kHzステレオのAAC音声をコピーします。ビットレートとGOP長は実験用の設定値です。

```sh
ffmpeg -i Sample_data/big_buck_bunny_1080p_h264_SD_Actvilla_1500kbps_old.ts -map 0:v:0 -map 0:a:0 \
  -c:v mpeg2video -profile:v main -pix_fmt yuv420p -flags +ilme+ildct \
  -b:v 3M -maxrate 4M -bufsize 1835008 -g 15 -bf 2 -c:a copy \
  -mpegts_pmt_start_pid 0x1e0 -streamid 0:0x810 -streamid 1:0x814 \
  -muxrate 4705920 -f mpegts actvila-video-sd.tts
```

## アクトビラ ビデオ・フル向け HD H.264

リポジトリのHDサンプルは1440×1080のH.264 High Profileです。
映像・音声をコピーし、サンプルと同じPMT・映像・音声PIDを指定します。

```sh
ffmpeg -i Sample_data/big_buck_bunny_1080p_h264_HD_Actvila_3000kbps.ts -map 0:v:0 -map 0:a:0 \
  -c copy -mpegts_pmt_start_pid 0x1e0 -streamid 0:0x810 -streamid 1:0x814 \
  -muxrate 4705920 -f mpegts actvila-video-full-hd.tts
```

別の素材からHD映像を再エンコードする場合は、`libx264` を有効にしたビルドを
使用できます。次は16:9のプログレッシブ素材を使う実験例です。

```sh
ffmpeg -i input.mp4 -map 0:v:0 -map 0:a:0 \
  -vf "scale=1440:1080,setsar=4/3,fps=30000/1001" -pix_fmt yuv420p \
  -c:v libx264 -profile:v high -level:v 4.0 -b:v 3M -maxrate 4M -bufsize 4M -g 30 \
  -c:a aac -profile:a aac_low -ar 48000 -ac 2 -b:a 192k \
  -mpegts_pmt_start_pid 0x1e0 -streamid 0:0x810 -streamid 1:0x814 \
  -muxrate 4705920 -f mpegts actvila-video-full-hd.tts
```
