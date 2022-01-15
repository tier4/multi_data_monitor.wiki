# File Format

| Key      | Type   | Description                        |
| -------- | ------ | ---------------------------------- |
| version  | String | コンフィグファイルのバージョン          |
| root     | String | ルート要素となるオブジェクトの識別子     |
| defaults | List   | Monitor Class に適用するデフォルト設定 |
| monitors | Dict   | Monitor Object の定義               |

## Version

バージョンごとのサポート状況は以下の通り。

| Format Version | Software Version |
| -------------- | ---------------- |
| alpha          | v0.1.0           |

## Root

ルート要素として使用したい Monitor Object の識別子を指定する。

## Defaults

Monitor Class に対してデフォルト値を指定する。指定可能な属性については Monitor Class の詳細ページを参照。

## Monitors

Monitor Object の定義を行う。キーには任意の文字列を識別子として指定し、別のオブジェクトを参照するときに使用する。
