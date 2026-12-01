# L-SMASH-Works-Auto-Builds

## English
This is an unofficial build of the default branch of L-SMASH Works for [VFR-maniac version](https://github.com/VFR-maniac/L-SMASH-Works) and [Mr-Ojii version](https://github.com/Mr-Ojii/L-SMASH-Works).

The L-SMASH library uses the [official version (dev branch)](https://github.com/l-smash/l-smash.git) , [Mr-Ojii version](https://github.com/Mr-Ojii/l-smash.git) and [vimeo version](https://github.com/vimeo/l-smash.git).

As of 2026-10-25, only builds for the following are supported.
|                          | AviSynth | AviUtl | AviUtl ExEdit2 | VapourSynth |
|:-------------------------|:--------:|:------:|:--------------:|:-----------:|
| Mr-Ojii_Mr-Ojii          |    ✅    |   ✅   |       ✅       |      ✅     |
| Mr-Ojii_vimeo            |    ✅    |   ✅   |       ✅       |      ✅     |
| Mr-Ojii_l-smash-dev      |    ✅    |   ✅   |       ✅       |      ✅     |
| VFR-maniac_Mr-Ojii       |    ー    |   ✅   |       ー       |      ✅     |
| VFR-maniac_vimeo         |    ー    |   ✅   |       ー       |      ✅     |
| VFR-maniac_l-smash-dev   |    ー    |   ✅   |       ー       |      ✅     |

### Recommended Installation
#### AviSynth
1. Download the .zip marked as recommended from the Releases page.
2. Extract the .zip file.
3. Place `LSMASHSource.dll` from the directory for your architecture (`x86` or `x64`) inside the `AviSynth` folder into AviSynth's default directory.
4. If `LWLibavVideoSource` etc. works, installation is complete. If it does not work, the zip download may be corrupted; please repeat from step 1.

#### AviUtl
1. Download the .zip marked as recommended from the Releases page.
2. Extract the .zip file.
3. Place `lwcolor.auc, lwdumper.auf, lwinput.aui, lwinput64.aui, lwmuxer.auf` from the `AviUtl` folder into `<folder of aviutl.exe>/plugins`.
4. Launch AviUtl and confirm that `L-SMASH Works File Reader` is listed under `File` → `SETTINGS` → `Import Plugins Priority`.
5. If it is listed, installation is complete. If not, the zip download may be corrupted; please repeat from step 1.

#### AviUtl ExEdit2
1. Download the .zip marked as recommended from the Releases page.
2. Extract the .zip file.
3. Place `lwinput.aui2` from the `AviUtl2` folder into `C:\ProgramData\aviutl2\Plugin`  
  * Make sure the file is `lwinput.aui`**2**.
4. Launch AviUtl ExEdit2 and confirm that `L-SMASH Works File Reader for AviUtl2` is listed under `Setting` → `Plugin`  
  * It must be `L-SMASH Works File Reader` **for AviUtl2**. If the `for AviUtl2` suffix is missing, you have installed the regular version by mistake and it may not work correctly.
5. If it is listed, installation is complete. If not, the zip download may be corrupted; please repeat from step 1.
6. This is optional, but if you want `L-SMASH Works File Reader for AviUtl2` to read `.mp4` and `.mov` files, raise its priority above `Media Foundation file reader`.

#### VapourSynth
1. Download the .zip marked as recommended from the Releases page.
2. Extract the .zip file.
3. Place `libvslsmashsource.dll` from the directory for your architecture (`x86` or `x64`) inside the `VapourSynth` folder into VapourSynth's default directory.
4. If `core.lsmas.LWLibavSource` etc. works, installation is complete. If it does not work, the zip download may be corrupted; please repeat from step 1.

Translated by DeepL

## 日本語
[VFR-maniac氏版](https://github.com/VFR-maniac/L-SMASH-Works)と[Mr-Ojii版](https://github.com/Mr-Ojii/L-SMASH-Works)のL-SMASH Worksのdefaultブランチの非公式ビルドです。

L-SMASHのライブラリは[公式版(devブランチ)](https://github.com/l-smash/l-smash.git)と[Mr-Ojii版](https://github.com/Mr-Ojii/l-smash.git)と[vimeo版](https://github.com/vimeo/l-smash.git)を使用しています。

2026-10-25 現在、以下のプラグインのビルドに対応しています。
|                          | AviSynth | AviUtl | AviUtl ExEdit2 | VapourSynth |
|:-------------------------|:--------:|:------:|:--------------:|:-----------:|
| Mr-Ojii_Mr-Ojii          |    ✅    |   ✅   |       ✅       |      ✅     |
| Mr-Ojii_vimeo            |    ✅    |   ✅   |       ✅       |      ✅     |
| Mr-Ojii_l-smash-dev      |    ✅    |   ✅   |       ✅       |      ✅     |
| VFR-maniac_Mr-Ojii       |    ー    |   ✅   |       ー       |      ✅     |
| VFR-maniac_vimeo         |    ー    |   ✅   |       ー       |      ✅     |
| VFR-maniac_l-smash-dev   |    ー    |   ✅   |       ー       |      ✅     |

### おすすめ導入方法
#### AviSynth
1. Releases ページより、おすすめとされている .zip をダウンロード
2. zip ファイルを解凍
3. zipを解凍したフォルダ内の `AviSynth` フォルダ内の `x86`, `x64` のいずれかの使用アーキテクチャのディレクトリに入っている `LSMASHSource.dll` を AviSynth の規定のディレクトリに配置
4. `LWLibavVideoSource` などで確認ができたら導入完了です。確認ができない場合、zip のダウンロード不良の可能性があるため、手順1からやり直してください。

#### 無印AviUtl
1. Releases ページより、おすすめとされている .zip をダウンロード
2. zip ファイルを解凍
3. zipを解凍したフォルダ内の `AviUtl` フォルダ内の `lwcolor.auc, lwdumper.auf, lwinput.aui, lwinput64.aui, lwmuxer.auf` を `<aviutl.exeのフォルダ>/plugins` に配置
4. AviUtl を起動し、`ファイル`→`環境設定`→`入力プラグイン優先度の設定`に`L-SMASH Works File Reader`が追加されていることを確認
5. 確認ができたら導入完了です。確認ができない場合、zip のダウンロード不良の可能性があるため、手順1からやり直してください。

#### AviUtl ExEdit2
1. Releases ページより、おすすめとされている .zip をダウンロード
2. zip ファイルを解凍
3. zipを解凍したフォルダ内の `AviUtl2` フォルダ内の `lwinput.aui2` を `C:\ProgramData\aviutl2\Plugin` に配置  
  ※「lwinput.aui**2**」 である必要があります。確認してください。
4. AviUtl ExEdit2 を起動し、`設定`→`入力プラグインの設定`に`L-SMASH Works File Reader for AviUtl2`が追加されていることを確認  
  ※「L-SMASH Works File Reader **for AviUtl2**」 である必要があります。 `for AviUtl2` の表記がない場合、誤って無印版を導入しているため、正常に動作しない可能性があります。
5. 確認ができたら導入完了です。確認ができない場合、zip のダウンロード不良の可能性があるため、手順1からやり直してください。
6. これは必須ではありませんが、`L-SMASH Works File Reader for AviUtl2` に `.mp4` や `.mov` を読み込ませたい場合、`Media Foundation file reader` より優先度を高くしてください。

#### VapourSynth
1. Releases ページより、おすすめとされている .zip をダウンロード
2. zip ファイルを解凍
3. zipを解凍したフォルダ内の `VapourSynth` フォルダ内の `x86`, `x64` のいずれかの使用アーキテクチャのディレクトリに入っている `libvslsmashsource.dll` を VapourSynth の既定のディレクトリに配置
4. `core.lsmas.LWLibavSource` などで確認ができたら導入完了です。確認ができない場合、zip のダウンロード不良の可能性があるため、手順1からやり直してください。
