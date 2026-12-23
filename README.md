# kushuel（クシュ）｜AIを使った研究・開発と検証

「イオン風でリンゴを1個、浮かせられるかな？」と気になって、AIとシミュレーターを作りました。

> コードつけたままでなにに使うの？ｗ

それで電池を積んだら、今度はリンゴを降ろしても浮かない。気がついたら「推進器の熱で気球を膨らませられないか」まで考えてました。だいたいいつもこんな感じですｗ

<details>
<summary>🍎 リンゴを浮かせたい。思考の流れを読む</summary>

リンゴは200 g。推力は足りそうに見えたのに、電池と機体も一緒に浮かせるとなると、全然足りない。電池を倍にしてみたら、増えた推力より電池の重さの方が大きい。

機体を軽くして、電池と推進器の性能を上げたと仮定してみました。ようやく10秒で約23 cm浮上。**リンゴはまだ載ってません。**

> そっかーリンゴなんか浮かしてる場合じゃないわ

そこから200 gを載せて浮く条件を探して、今度は横風を吹かせてみました。風を止めて次に試したのが、電池の電圧低下と推進器の発熱。片方ずつなら浮いていられたのに、両方入れたら、電池が約9割残ったまま地面に戻ってきました。

それなら、排熱を気球に使えないかな？

> でもさ・・・使えるものは使わないと浮かないｗ

AIと作った簡易モデルでの計算です。実機での飛行と、排熱を気球に使う案は未検証です。

</details>

[X（@kushu_Poe）](https://x.com/kushu_Poe) では、AIで遊んでいて気になったことや、ゲームの話をしていますｗ

私は英語もプログラムコードも、自力では読み書きできません。AIと日本語で対話しながら、何を調べるか、次に何を試すか、どの結果を採用するかを私が決めています。

**研究テーマ**  
AIを使った仮説の検証と反証、プログラミング言語とコンパイラ、既存ソフトウェアとAIの連携、将棋AIの比較実験、経済シミュレーション。

**公開している記録**

- [研究・開発の活動紹介](https://github.com/kushuel-pixel/ai-development-notes-public) · [活動年表](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/TIMELINE.md)
- [将棋AIの比較実験](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/shogi.md) · 指し手が変わった理由を探り、別の開始局面で強さを再試験
- [ゲームの試作](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/janken.md) · [Path of Buildingの調査](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/pob.md)
- [4×4ライツアウト](https://github.com/kushuel-pixel/lean-lights-out-4x4) · [数学とLean 4による形式検証](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/math.md) · [ACCの研究記録](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/acc.md)

*I rely on AI to read and write both English and code. I work with AI in Japanese to build software and test hypotheses. I decide what to explore and which results to use. My public repositories include selected examples of formal verification in Lean 4.*
