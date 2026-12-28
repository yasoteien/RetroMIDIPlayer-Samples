# Retro MIDI Player 見本データ（WRD / RMP） / Sample data

[Retro MIDI Player](https://apps.apple.com/jp/app/retro-midi-player/id6800318755) 1.8 で作った WRD と RMP の見本です。
曲・歌詞・絵・動画・声は、どれもこの見本のために新しく作ったものです。

Samples of WRD and RMP made with Retro MIDI Player 1.8. The music, lyrics, pictures, video and voice were all made new for these samples.

## 中身 / Contents

| フォルダ / Folder | 中身 / What it is |
|---|---|
| `WRD_Karaoke` | 作成画面（マウス操作）だけで作ったカラオケ WRD。16色の絵（MAG）つき。`.wrdproj` を作成画面で開くと、作り方がそのまま見られます / A karaoke WRD made only with the mouse in the authoring screens. Open the `.wrdproj` to see how it was made. |
| `WRD_Showcase` | 上の WRD に、当時の命令（`@GMOVE`・`@PAL`・`@FADE`）を手で書き足した版。幕開け・日の出・ホワイトアウト / The same WRD with hand-written commands: curtain, sunrise, white-out. |
| `RMP_StarVector` | 新形式 RMP の見本。減色なしの絵・解説の声・動画を1つの `.RMP` に。画面に日本語と英語で説明が出ます / A sample of the new RMP format: full-colour pictures, narration and video in one file, with on-screen Japanese/English captions. |
| `RMP_PageMekureba` | 歌入りのデモ曲「ページをめくれば」（約1分50秒）。H.265 の動画6本・歌詞・歌声つき。伴奏は GS 音源（SC-88Pro など）向けです / A demo song with vocals (about 1 min 50 s): six H.265 video clips, lyrics and voice. The backing is for a GS sound module such as the SC-88Pro. |

## 使い方 / How to use

1. フォルダごとダウンロードし、中のファイルを同じフォルダに置いたままにします。
2. Retro MIDI Player で `.mid` を開いて再生し、「WRD」（⌘7）を押します。
3. 初めてのときだけ、曲のあるフォルダの読み取りを「許可」してください（絵・声・動画を同じフォルダから読むためです）。

1. Download a folder and keep its files together.
2. Open the `.mid` in Retro MIDI Player, play it and press WRD (Command-7).
3. The first time, allow read access to the song's folder (pictures, voice and video are read from it).

### ポメラ DM250 で再生する / On the Pomera DM250

`RMP_PageMekureba` は、[ポメラ DM250 用の SD イメージ](https://github.com/yasoteien/pomera-dm250-image/releases/latest)に入っている rmp-jukebox でも再生できます。動画は RK3128 の動画デコーダーでデコードします。

`RMP_PageMekureba` also plays in rmp-jukebox, included in the [SD image for the Pomera DM250](https://github.com/yasoteien/pomera-dm250-image/releases/latest). The video is decoded by the RK3128 hardware decoder.

### RMP を再生できるアプリ / Apps that play RMP

| アプリ / App | 必要なバージョン / Version |
|---|---|
| Retro MIDI Player（macOS） | 1.8.0 以降 / or later |
| Retro MIDI Player Mobile（iPhone・iPad） | 1.7.0 以降 / or later |
| Logic Pro・GarageBand（Mac、Audio Unit） | Retro MIDI Player 2.0.0 以降 / or later |
| Cubase（Mac） | Retro MIDI Player 2.0.0 以降と [VST3 ラッパー](https://github.com/yasoteien/RetroMIDIPlayer-VST3Wrapper) / Retro MIDI Player 2.0.0 or later and the [VST3 wrapper](https://github.com/yasoteien/RetroMIDIPlayer-VST3Wrapper) |

DAW では、曲を開いた後に「画面」タブの「台本のフォルダを取り込む…」で、曲のフォルダを選びます。伴奏は内蔵の GS 互換音源で鳴ります。

In a DAW, open the song, then import its folder from the plug-in's screen tab. The backing plays on the built-in GS-compatible synth.

## 利用条件 / License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)。作者名（夜想庭園 / Retro MIDI Player）を示せば、改変・再配布・作品への利用は自由です。

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, adapt and share these files if you credit 夜想庭園 / Retro MIDI Player.

## リンク / Links

- Mac App Store: https://apps.apple.com/jp/app/retro-midi-player/id6800318755
- サポート / Support: https://sites.google.com/view/retro-midi-player
