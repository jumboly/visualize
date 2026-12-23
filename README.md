# visualize

データ構造やアルゴリズムを可視化したスライドの置き場です。`index.html` から各スライドへリンクしています。

公開ページ: https://www.jumboly.jp/visualize/

| ディレクトリ | 内容 |
|---|---|
| [btree-rtree/](btree-rtree/) | B-treeとR-treeを可視化してみた（なぜXYの複合インデックスでは足りないのか？） |
| [value-reference/](value-reference/) | 値渡しなのに値が変わる？（値型・参照型と値渡し・参照渡しを可視化してみた） |
| [dijkstra/](dijkstra/) | ダイクストラ法を可視化して腹に落とす（6章構成のインタラクティブ教材。TypeScript + Vite。ビルド済みの `dist/index.html` を直接開ける） |
| [value-reference-v2/](value-reference-v2/) | 値渡しなのに値が変わる？ v2（同じテーマの別実装。表示中の C# を実行して結果を検証する `verify/` 付き） |
| [agent-loop/](agent-loop/) | AIエージェントの中を流れるテキスト（エージェントプログラムとモデルのやり取りを、基本形・スキル・MCP・サブエージェントの4段で可視化） |
| [agent-trust/](agent-trust/) | どこを信用して、どこを信用しないか（AIエージェントの中の、確率的な所と決定論的な所の境界の話。`agent-loop/` の仕組みをもとにした短い発表用） |
| [agent-stance/](agent-stance/) | AIエージェントの使い方（ノウハウを追いかけず、土台を固めるという向き合い方の話。`agent-trust/` の内容を含む15分枠の発表用） |

## 追加するとき

1. `<スライド名>/index.html` を作ります。依存ファイルも同じディレクトリに置き、ブラウザで直接開けるようにします。
2. ルートの `index.html` の `<ul>` にカードを 1 つ追加します。
3. 上の表に 1 行追加します。
