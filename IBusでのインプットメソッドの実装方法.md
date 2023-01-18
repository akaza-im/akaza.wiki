ibus は fcitx などと同じレイヤーの日本語入力フレームワークです。
どのように実装すれば良いのでしょうか。

ibus は /usr/share/ibus/component/*.xml に設定ファイルをおくと読んでくれます。

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- filename: akaza.xml -->
<component>
    <name>org.freedesktop.IBus.Akaza</name>
    <description>Akaza - kana kanji converter</description>
    <version>0.0.1</version>
    <license>MIT</license>
    <author>Tokuhiro Matsuno &lt;tokuhirom@gmail.com&gt;</author>
    <homepage>https://github.com/tokuhirom/ibus-akaza</homepage>
    <exec>/home/tokuhirom/dev/akaza/ibus-akaza/ibus-akaza-debug.sh --ibus</exec>
    <textdomain>ibus-akaza</textdomain>
    <engines>
        <engine>
            <name>akaza</name>
            <longname>akaza</longname>
            <description>Akaza - Kana Kanji Converter</description>
            <language>ja</language>
            <license>MIT</license>
            <author>Tokuhiro Matsuno &lt;tokuhirom@gmail.com&gt;</author>
            <icon>/usr/share//ibus-akaza/akaza.svg</icon>
            <icon_prop_key>InputMode</icon_prop_key>
            <layout>us</layout>
            <layout_variant></layout_variant>
            <layout_option></layout_option>
            <hotkeys></hotkeys>
            <symbol>昆</symbol>
            <setup></setup>
            <version></version>
            <textdomain></textdomain>
            <rank>0</rank>
        </engine>
    </engines>
</component>
```

akaza の場合は上記のように設定しています。
特に設定しなくてはいけないのは以下の3つぐらい。

- `icon` のところでは svg を指定できます。akaza は現在 @tokuhirom が雑につくった適当なアイコンが設定されます。誰かもっといいのを作って欲しい。
- `icon_prop_key` を `<icon_prop_key>InputMode</icon_prop_key>` のように設定すると、入力モードに応じてシンボルが表示されるようになるので実は僕の力作のアイコンが表示されている期間は一瞬です(起動するまでのあいだにすぎません)
- `exec` に指定されているコマンドが実行されます。

`exec` で指定されるコマンドにはなんでもいい。
が、現実的には ibus のライブラリは C と python が公式で提供されている。とはいえ、本格的な日本語入力メソッドを作るなら、python で UI を作るとしても、変換ロジックは C, C++, Rust, Zig などのコンパイル言語で書くのがオススメです。日本語入力メソッドは、こまかい文字列を大量につくることになるし、グラフの最短経路をたどる処理が必要になるので Python だと速度がすこし厳しいかもです。

基本的には ibus は DBus という汎用プロトコルの上で動くので、別になんの言語でもいいのだが、現実的にはバインディングライブラリとか使わないとしんどいと思います。

# 実装のコツ

ibus は lookup_table, preedit, auxiliary_text あたりをおさえるといいです。

- lookup_table は変換候補が出て来るところ
- preedit は変換が開始する前の入力中の文字列です
- auxiliary_text はポップアップで出る文字列です。

