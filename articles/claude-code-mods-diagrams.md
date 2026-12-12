---
title: "Claude Code modsで図解を試す"
emoji: "🎄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["claudecode", "mermaid"]
published: true
---

この記事は [株式会社カオナビ - Qiita Advent Calendar 2026](https://qiita.com/advent-calendar/2026/kaonavi) のシリーズ1の 12日目です。

## はじめに

Claude Codeを用いて開発する時間が増えるにつれて、エディターを開いて自らコードを記述することはほとんど無くなり、Claude Code上で指示のみ出して実装はAIエージェントへ任せるようになりました。その結果として、人間が向き合う時間の多くは、コードを書くことではなくエージェントが返してくる出力結果を確認することへと移りました。

この出力は、高速で大量になりがちです。出力スタイルを変えれば応答を短くすることはできますが[^1]、作業が大きくなれば、計画、変更内容、理由、注意点といった、読まなければならないものは減りません。エージェントが出力する速度に、人間が読んで理解する速度は追いつきません。それでも、全部を読んで理解したうえで判断しようとすると、読むだけで大きな負担になります。

説明の中には、コード例、表などが混ざっていることがよくあると思います。文章だけでなく、これらを読み分けながら進める必要があり、負担は大きくなります。コード例や表も、量が多ければ読み切る気力が削がれるでしょう。

結果として、全て読み切れなかったり、誤って理解したり、適切に読解されることなく誤った判断が下されることもあると思います。

そこで今回は、[Claude Code mods](https://code.claude.com/docs/ja/plugins/mods/overview)を活用して、このClaude Codeにおけるエージェントの出力結果を人間が読み解く手助けになるような拡張を試みようと思います。

## Claude Code mods

Claude Code modsとは、2026年10月に発表された、Claude Code自体の外観や動作を変更する[プラグイン](https://code.claude.com/docs/ja/plugins/overview)のことを指します。[^2]

https://x.com/ClaudeDevs/status/2105721434807083061

> mod は Claude Code の外観と動作を変更する プラグイン です。JavaScript または TypeScript のイベントハンドラで構成されています。Claude Code はイベント（ツール呼び出し、送信されたプロンプト、インターフェイスの一部が描画されるなど）が発生したときにハンドラを呼び出し、ハンドラはイベントを監視したり、変更したり、引き継いだりできます。mod を使用して、各リクエスト後のコンテキストの満杯度をチャートするペインなど、Claude Code に独自の機能を追加します。
>
> https://code.claude.com/docs/ja/plugins/mods/overview

Claude Codeのセッションの中で動かすJavaScriptやTypeScriptを実装する必要がありますが、その実装自体をClaude Codeに任せることもできます。

Claude Code modsにより、ユーザー自身が自分の環境のClaude Codeの見た目をカスタマイズしたり、動作を書き換えたりすることが可能になります。プラグインなので、他のClaude Codeユーザーに共有することも可能です。

https://code.claude.com/docs/ja/plugins/mods/interface

## 図解のmodを試す

「はじめに」で触れたように、Claude Codeの出力には、[Mermaid](https://mermaid.js.org/)のコードや、文章だけでは追いにくい処理の流れが含まれることもあります。これらを図にして見られれば、読み解く負担を減らせるかもしれません。そこで、次の2つのmodを作りました。

- 会話に含まれるMermaidのコードを、図として描画する
- 文章だけでは追いにくい流れや動きを、Claudeにアニメーションとして作らせる

どちらも、自分ではmodのコードを実装していません。何を作りたいかをClaude Codeに相談し、実装はすべて任せました。人間の側でやったのは、何をどういう仕組みで作るかを決めることと、使ってみて気になった点を伝えることです。ただ、できあがったものを動かしてみて初めて、そもそも要求があいまいだったと気づく場面が何度もありました。

2つのmodは、どちらも結果を[ペイン](https://code.claude.com/docs/ja/plugins/mods/interface#open-a-pane-at-the-right-time)に描きます。ペインは、modが開ける独自の表示領域です。画面の幅に余裕があれば会話の横に並び、会話を続けている間も開いたままになります。中身はmodが自由に描けるので、会話の流れとは別の場所に、図やアニメーションを置いておけます。ただし、ペインは会話と画面を分け合うので、使える幅は限られます。図やアニメーションは、この狭い幅の中で成り立つように描く必要があります。

![左に会話、右にペインを並べたClaude Codeの画面。ペインにはシーケンス図が描かれている](/images/claude-code-mods-diagrams/pane.png)

Mermaidは、会話の中ではコードブロックのまま表示されます。コードブロックそのものを図に置き換えるmod[^3]もありますが、今回は会話をClaude Codeの出力のまま残すことを優先しました。会話のUIは書き換えず、会話の横に開いたペインへ図を描きます。

アニメーションも同じように、ペインに描きます。こちらは会話にあるものを描き直すのではなく、Claudeが説明に合わせてアニメーションの台本を書き、modがそれを再生します。処理の順序や状態の移り変わりのように、静止した図では読み取りにくいものも、動きがあれば理解しやすくなります。

なお、ここで紹介するmodは、Claude Code `2.1.346`で動作を確認しています。コードは次のリポジトリーで公開しています。

https://github.com/makotot/claude-code-mods

### Mermaidを図として描画する

Mermaidの図をペインに描くmodは、`render-mermaid`と名付けました。会話の中で直近にMermaidのコードブロックを含んでいたメッセージから図を取り出し、ペインに描画します。画像を表示するのではなく、罫線や記号などの文字を組み合わせて図を組み立てています。コマンドでペインを開いておくと、Claudeが応答を終えるたびに、新しく出てきたMermaidの図へ入れ替わります。

先ほどの画像は、Claudeが返した3つのMermaidのうち、シーケンス図をペインに描画したところです。DevがGitHubにPull Requestを出し、CIのチェック結果が返ってくる流れを表しています。

次の画像は、例として架空のプラグイン機構をクラス図で書かせ、ペインに描画したところです。属性とメソッドの区切りや、集約を表す◇の記号も、文字で描いています。

![会話に出力されたクラス図のMermaidと、それをペインに描画した図](/images/claude-code-mods-diagrams/render-mermaid-class.png)

このように、コードブロックのままでは内容をすぐに把握できないMermaidも、図として描画すれば構造をつかみやすくなります。ブラウザーやエディターのプレビューに貼り付けても図にはできますが、ペインに描けば、ターミナルから離れずにその場で確認できます。

#### 仕組み

`render-mermaid`は、内部的には主に3つのフックで動いています[^4]。

```mermaid
flowchart TD
  A["turn.complete<br/>応答が終わる"] -->|"会話からMermaidを探して保存"| D[("atom")]
  D -->|"値が変わると描き直す"| E["ui.render"]
  H["command.run<br/>/render-mermaid"] -->|"$.ui.open"| F["ペイン"]
  E -->|"描く"| F
```

Claudeの応答が終わると、[`turn.complete`フック](https://code.claude.com/docs/ja/plugins/mods/events#follow-a-turn)が呼ばれます。ここで`$.session.messages`を使い、前回読んだところ以降のメッセージを取得します。その中で直近にMermaidのコードブロックを含むメッセージを探し、図のソースを状態（[`atom`](https://code.claude.com/docs/ja/plugins/mods/interface#define-read-and-write-a-value)）に保存します。

ペインは、`/render-mermaid`を実行したときの[`command.run`フック](https://code.claude.com/docs/ja/plugins/mods/api#add-a-command)で、`$.ui.open`を呼んで開きます。ペインの中身を描くのは[`ui.render`フック](https://code.claude.com/docs/ja/plugins/mods/interface#pick-where-to-draw)です。`$.ui.resolve(e)`から`Box`や`Text`といった部品を受け取り、[JSX](https://code.claude.com/docs/ja/plugins/mods/interface#build-a-tree-from-elements)で組み立てて返します。描画中に読んだ状態が書き換わると、ペインは自動で描き直されます。そのため、応答のたびに保存した図が、そのままペインに反映されます。

```tsx
export const register: Register = on => {
  on('turn.complete', async ($, e, next) => {
    const result = await next(e)
    // 前回以降のメッセージを読み、Mermaidの図があれば状態に保存する
    const messages = await $.session.messages({ after: seen })
    const latest = messages.findLast(m => findBlocks(m.text).length > 0)
    if (latest) await update($, diagramsAtom, () => findBlocks(latest.text))
    return result
  })

  on('command.run', { command: 'render-mermaid' }, async $ => {
    await $.ui.open({ id: 'mermaid', title: 'Mermaid' })
    return {}
  })

  on('ui.render', { component: 'Pane', requestId: 'mermaid' }, async ($, e) => {
    const { Box, Text } = $.ui.resolve(e)
    const diagrams = await read($, diagramsAtom)
    // 図を、ペインの幅に収まる文字の行に変換する
    const lines = render(diagrams[0], e.props.bodyColumns)
    return (
      <Box flexDirection="column">
        {lines.map(segs => (
          <Text>{segs.map(s => <Text {...STYLE[s.style]}>{s.text}</Text>)}</Text>
        ))}
      </Box>
    )
  })
}
```

コード中の`render`は、Mermaidの図をペインに描く文字の行に変換します。その1行は、文字列とスタイルのペアの配列として持っています。スタイルは`{ color: 'success' }`のようなClaude Codeのテーマ色に対応させて、`Text`に渡します。

当初は、[beautiful-mermaid](https://github.com/lukilabs/beautiful-mermaid)を使って図を描いていました[^5]。しかし、beautiful-mermaidが返すのは描き終えた文字列だけです。色付けや強調などの表現を足そうとしても、beautiful-mermaidで描いた図には手を入れられません。beautiful-mermaidが対応していないGitグラフなどの図だけを、独自に描き足す方法もありますが、それでは図の種類によって表現がばらつきます。そこで、beautiful-mermaidは使わず、すべての図を同じ描画の仕組みで描くことにしました。すべての図の描画を自前で実装するのは、本来なら手間がかかりすぎて選びにくい方法です。実装をAIエージェントへ任せられるようになったことで、こうした選択肢も取りやすくなりました。
結果的に、beautiful-mermaidが対応していない図も含めて、どの図にも同じ色や強調の表現を使えるようになりました。

### 説明をアニメーションで見せる

説明をアニメーションで見せるmodは、`explain-in-motion`と名付けました。Claudeが台本を書き、modがそれをコマに分けて、ペインで一手ずつ再生します。一手ごとに、何が起きているかを示す1行の注釈が付きます。`/explain-in-motion`に説明してほしいことを添えて実行すると、Claudeに説明と台本づくりを頼めます。仕組みの上では、コマンドを使わなくても、動きで見せたほうが分かりやすいとClaudeが判断すればアニメーションを作れます。

次の画像は、Pull Requestを出してからCIの結果が返ってくるまでの流れを、Claudeに説明させたところです。Claudeは会話で短く説明しつつ台本を書き、ペインではDev・GitHub・CIの間のやりとりが一手ずつ再生されます。

![Pull Requestを出してからCIの結果が返るまでのDev・GitHub・CIのやりとりを、ペインでアニメーション再生している様子](/images/claude-code-mods-diagrams/explain-in-motion.gif)

#### 仕組み

`explain-in-motion`の中心は、2つの部品です。1つはClaudeが呼び出せるツール、もう1つはそのツールに渡す台本です。全体の流れは次のとおりです。

```mermaid
sequenceDiagram
  participant U as 人間
  participant C as Claude
  participant T as ツール（tool.run）
  participant P as ペイン
  U->>C: 説明を頼む
  Note over C: ツールの説明を読み、<br/>動きで見せるべきか判断する
  Note over C: 種別（kind）を選び、<br/>共通のスキーマと種別ごとの決まりに沿って<br/>台本を書く
  C->>T: animateを呼ぶ（引数は台本のJSON）
  Note over T: 種別ごとの決まりを検査する
  alt 決まりに合わない
    T-->>C: deny（理由）
    C->>T: 直した台本で呼び直す
  end
  T->>P: 台本を保存し、ペインを開いて再生を始める
  T-->>C: result（再生を始めた）
  loop 一定間隔ごと
    P->>P: コマを1つ進めて描き直す
  end
```

ツールは、[`$.tool.register`](https://code.claude.com/docs/ja/plugins/mods/api#add-a-tool)で登録する定義と、呼ばれたときに動く`tool.run`フックでできています。

登録したツールは、[MCP](https://code.claude.com/docs/ja/mcp)のツールと同じ形の名前になります。ただし、外部にMCPサーバーがあるわけではありません。mod自身が登録したツールを、同じセッションのClaudeが使う形です。台本が決まりに合っていなければ、`tool.run`フックが`{ deny: ... }`で理由を返し、台本を直して呼び直すよう促します。

```tsx
on('session.start', async ($, e, next) => {
  await $.tool.register({
    name: 'animate', // Claudeからは mcp__explain-in-motion__animate という名前で見える
    description: 'Play a short animation in the motion pane beside the chat, from a script you write. ...', // Claudeがツールを使うか判断する材料
    whenToUse: 'When an explanation depends on order, back-and-forth, timing overlap, stacking or state changes.', // 同上
    inputSchema, // 台本のスキーマ（JSON Schema）
    isReadOnly: true,
  })
  return next(e)
})

on('tool.run', { tool: 'mcp__explain-in-motion__animate' }, async ($, e) => {
  const checked = validate(e)
  // 台本が不正なら、理由を添えて差し戻し、直して呼び直すよう促す
  if (!checked.ok) return { deny: 'Script rejected; fix and call again:\n- ' + checked.errors.join('\n- ') }
  await show($, checked.script) // 状態に保存し、ペインを開いて再生する
  return { result: 'Animation accepted. It is playing in the motion pane.' }
})
```

台本は、このツールを呼ぶときの引数です。Claudeは、何がどの順で起きるかをJSONで書くだけです。箱や矢印をどこに置き、どう動かすかは、modが決めます。先ほどの画像では、Claudeが以下の台本を書いていました（一部省略）。

```json
{
  "kind": "flow",
  "title": "PR作成からCI結果が返るまで",
  "nodes": [
    { "id": "dev", "label": "Dev" },
    { "id": "gh", "label": "GitHub" },
    { "id": "ci", "label": "CI" }
  ],
  "steps": [
    { "from": "dev", "to": "gh", "label": "git push", "note": "開発者がフィーチャーブランチをGitHubへpushする" },
    { "from": "dev", "to": "gh", "label": "PRを作成", "note": "そのブランチからmainへのPull Requestを作る" },
    { "from": "gh", "to": "ci", "label": "webhook: pull_request", "note": "GitHubがPRイベントをCIに通知する" },
    { "from": "ci", "to": "gh", "label": "status: success/failure", "note": "終わるとCIが結果をコミットステータスとして報告する" },
    { "from": "gh", "to": "dev", "label": "チェック結果を通知", "note": "GitHubがPR上に結果を表示し、開発者に通知する" }
  ]
}
```

台本は、modの中でアニメーションのコマの列に変換します。`steps`の1つは、矢印が伸びていく数コマと、注釈を読む間止まっている数コマからできています。再生では、[`$.clock.every`](https://code.claude.com/docs/ja/plugins/mods/interface#redraw-on-a-timer)で一定間隔ごとにコマ番号を進め、状態へ書き込みます。`ui.render`は状態から現在のコマを読んで描くので、コマ番号が進むたびにペインが描き直され、アニメーションになります。

## おわりに

2つのmodで、Claude Codeの出力をペインで図やアニメーションにして見られるようになりました。ただ、図解は理解を助けるものであって、理解そのものではありません。本質を捉えて構造を整理しないまま図にしても、見やすいだけで理解にはつながらない図になります。

なお、今回の2つのmodは、ペインの中身を`Box`や`Text`といった部品を組み合わせて描いています。modのAPIには、マスごとに文字・文字色・背景色を指定できる[`Raster`](https://code.claude.com/docs/ja/plugins/mods/interface#draw-a-grid-of-colored-cells)もあり、`$.ui.blit`でペインを描き直さずにマスだけを塗り替えることもできます。見せ方には、まだ工夫の余地がありそうです。

[^1]: [出力スタイル](https://code.claude.com/docs/ja/output-styles)は、Claudeの応答のロール、トーン、形式を設定する指示です。組み込みの`Concise`を選ぶと、導入部や終了時の要約を省いた短い応答になります

[^2]: Claude Code [`2.1.287`](https://code.claude.com/docs/en/changelog#2-1-287)以上のバージョンで利用可能になります

[^3]: https://github.com/NahumLitvin/prismantis

[^4]: modのAPIの詳細は、公式ドキュメントから案内されている[型宣言](https://github.com/anthropics/claude-code/blob/ec74d79ab9a5dac3a50308dcb56ba69edcea78f1/mods/types/claude-code.d.ts)に、コメントとして書かれています

[^5]: [beautiful-mermaidを使用しているmodの例](https://github.com/galElmalah/claude-mods/tree/f7e8416f994738293cb39fea75cc9f0ba387e91a/claude-mermaid#how-it-works)
