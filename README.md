# mc_fs

mc_fs のコードと文書は OpenAI の Codex が作成しました。同梱する nbt_util は別プロジェクトです。

Minecraft Java Edition 26.4.1 用の仮想ファイルシステムです。初版は `mc26.4.1-v0.1.0-r1` です。

このパックをワールドの `datapacks/` に配置し、`/reload` を実行します。ファイルはワールドのコマンドストレージに保存されます。`nbt_util` 名前空間を同梱しているため、別の依存パックは不要です。

同梱する [nbt_util](https://github.com/daijirin-tea/nbt_util) は `namespace-26.3` ブランチの `namespace-mc26.3-v1.0.0-r1` に対応します。名前空間のライセンスは [data/nbt_util/LICENSE](data/nbt_util/LICENSE) を参照してください。

[関数一覧と使用例](data/mc_fs/README.md)
