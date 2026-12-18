# Brass & BigBand Studio (Bigband-musictool-app)

`HomageLoop Studio v4.4.3` をベースに、**ビッグバンド・ブラスバンド（吹奏楽・マーチング・ニューオーリンズ・ラテン・ファンクブラス）**向けに転用・拡張した自動演奏生成＆アレンジスタジオです。

単一HTMLファイル（`index.html`）で完結しており、PC・iPhone・iPad のブラウザからそのまま起動・演奏・WAV書き出しが可能です。

## 主な機能

### 1. ビッグバンド＆ブラス演奏 自動生成エンジン
- **7つの専用バンドスタイル**:
  - **Classic Swing**: 王道ビッグバンド（ウォーキングベース＋ライド＋サックスソリ＋ブラススタブ）
  - **Up-Tempo Bebop**: 高速スウィング・ジャズ
  - **Jazz Ballad**: フリューゲルホルン＆サックス中心のバラード
  - **Concert March**: 吹奏楽・マーチ（チューバ2ビート＋マーチングスネア＋ファンファーレ）
  - **New Orleans**: セカンドライン＆スーザフォン
  - **Latin Mambo**: トゥンバオベース＆モントゥーノピアノ＆カウベル
  - **Funk Brass**: 16ビート・ポケット＆鋭いホーンスタブ
- **管楽器向けキー＆スケール**: Bb / Eb / F / C / Ab などの管楽器定番キー、Major / Minor / Blues / Dorian / Mixolydian に対応。
- **編曲アルゴリズム**:
  - 4-Way Close / Drop-2 / Brass Band ファンファーレ / ユニゾンなどのホーン・ボイシング
  - セクション間のコール＆レスポンス自動生成
  - 次のコードへ滑らかに繋がるウォーキングベース（半音アプローチノート）
  - ホーン隊 / サックス隊 / リズム隊のみの個別再生成、選択小節の Tutti ハモリ化
- **スウィング感（Swing Feel）調整**: 0%（ストレート）〜85%（ハードスウィング）をリアルタイムおよびWAV書き出しの両方に反映。

### 2. 6セクション構成＆リアル生楽器 SoundFont 音源エンジン
- **リアル生楽器サンプル（SoundFont）自動ロード**:
  - 公開 General MIDI SoundFont（`FluidR3_GM` / `MusyngKite`）から、各楽器の実用音域サンプルを自動取得してピッチ補間再生します。
  - リアルタイム演奏だけでなく **WAV書き出し** でもリアル生楽器サンプルが適用されます。
  - ビッグバンドのステージ配置を再現したステレオパンニングに対応。
  - オフライン時や読込中、または「⚡ 軽量シンセ」切替時は内蔵 Web Audio シンセエンジンへ自動フォールバックします。
- **🎺 Trumpets**: Lead Trumpet / Brass Tutti / Harmon Mute / Flugelhorn / Cornet
- **🎷 Saxophones**: Alto Sax / Tenor Sax / Sax Soli / Baritone Sax / Clarinet & Woodwinds
- **📯 Trombones**: Trombone Section / French Horn / Euphonium / Cup Mute / Bass Trombone
- **🎹 Piano / Rhythm**: Jazz Grand Piano / Freddie Green Guitar / Vibraphone / Hammond B3 / Concert Harp
- **🎻 Bass / Tuba**: Upright Walking / Concert Tuba / Sousaphone / Acoustic Slap / Funk Bass
- **🥁 Drums / Perc**: 8レーン（BassDrum / Snare / RideCym / HiHat / Rim / Tom・Timp / Crash / Cowbell）

### 3. ローカル `.sf2` 読込＆マルチトラック MIDI (`.mid`) 書き出し
- **📂 `.sf2`（SoundFont 2）ファイル読み込み**:
  - 純JSのオンデマンド `.sf2` パーサーを内蔵。`GeneralUser GS.sf2` や `MuseScore_General.sf2` などお好みの SoundFont をブラウザへ直接読み込んで、ループ再生付き・完全オフラインで演奏＆WAV書き出しできます。
- **🎼 マルチトラック MIDI（`.mid` / SMF Format 1）書き出し**:
  - 6セクション分離・楽器名・GM Program Change・パン／ボリューム・スウィング・アーティキュレーション・Ch.10 GMドラムマップを含めて `.mid` 書き出し。
  - **MuseScore 4（無料の Muse Sounds）** や **GarageBand / DAW** でそのまま開くだけで、生録音レベルのビッグバンド演奏＆楽譜化が可能です。

### 4. 既存の充実した制作・編集機能を継承
- **STEP 1**: 内蔵デモ・音声/動画ファイル・マイク録音・YouTube参照からの5バンドアレンジ自動生成
- **STEP 2**: 最大64小節構成（12小節ブルース / 16小節 / 32小節AABA / 64小節フル）、シャウトコーラス（全ホーンTutti化）＆直前ドラムフィル自動挿入、ジャズ＆マーチコード進行適用
- **STEP 3**: ソロ＆ホーンフレーズ3案ジェネレーター、Piano Roll Pro、8レーン Drum Matrix、6セクションミキサー、25鍵盤/8パッド演奏ドロワー、フル楽曲＆シームレス・テールラップWAV書き出し

## 使い方

`index.html` をブラウザで直接開くか、任意のローカルHTTPサーバー（または GitHub Pages）で配信してご利用ください。
