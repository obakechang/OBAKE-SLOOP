# OBAKE-SLOOP

**M-VAVE FM-1** でコードを打ち込むと、ベース、アルペジオ、ドラムがその進行に合わせて動きます。コードごとに発音の位置を変えて、4トラックのループを作れる非公式ファームウェアです。

[ダウンロード / Downloads](#ダウンロード--downloads) · [日本語操作ガイド](MANUAL-ja.md) · [不具合報告 / Issues](https://github.com/obakechang/OBAKE-SLOOP/issues)

> **更新前に作業中の曲を保存してください。** 別バージョンからの初回起動は空のプロジェクトで始まり、以前のオートセーブが上書きされます。A〜Dに保存し、必要なデータをバックアップしてください。

## ダウンロード / Downloads

- **ファームウェア / Firmware:** [OBAKE-SLOOP 0.9.13-fix2 (.fwsc)](OBAKE-SLOOP-0.9.13-fix2.fwsc) を開き、右上のダウンロードボタン（Download raw file）を押してください。 / Open the file page and select **Download raw file**.
- **PDFマニュアル / PDF manuals:** [日本語](OBAKE-SLOOP-0.9.13-fix2_User_Manual_JP.pdf) · [English](OBAKE-SLOOP-0.9.13-fix2_User_Manual_EN.pdf)
- **対応ソース / Corresponding source:** このリポジトリのReleasesにはまだ掲載されていません。 / Not yet listed under Releases.

## 最初の4小節

1. 空のプロジェクトで **SELを長押し**。赤ノブでコードセットを選び、鍵盤で試奏します。
2. 停止中に **SEQ** を押し、STEPを4、BARSを1に設定。鍵盤でコードを4つ入力し、**PLAY** で再生します。
3. 緑の **SEEK** でステップを選び、**EDIT** を短く押します。16個の白鍵でコードの発音位置を編集できます。
4. **EDIT** で戻り、**SEL** を短く押すと CHORD → BASS+ → ARP → DRUM AUTO の順に切り替わります。

## English

Unofficial four-track groovebox firmware for the M-VAVE FM-1. Enter a chord progression, shape each step with 16 editable hit positions, and build an accompaniment with BASS+, arpeggios and automatic drums.

**Back up your work before updating.** The first boot after a version change starts an empty project and overwrites the previous autosave. Save your current song to a scene first.

## Firmware & source

The **.fwsc** file above is for the FM-1. GitHub’s automatic source archives for this repository are not the corresponding firmware source.

Based on [SLOOP 2.8.5](https://github.com/isod89/sloop-fm1) and [Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita / Hügelton Instruments. Firmware code is GPL-3.0-only. See `src/LICENSE`, `src/LICENSING.md` and `src/LICENSES/` in the full package for credits and separate asset terms.
