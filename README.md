# kushuel（クシュ） · Building and testing ideas with AI

## 🍎 Can ionic wind lift an apple? ｜ イオン風でリンゴは浮くか？

> We finally got it off the ground. We hadn’t even put the apple on it yet.  
> やっと浮いた。まだリンゴ載せてないんだけどｗ

[![A 200 g apple in a simulated 9 m/s gust. The rig touches down at 2.4× thrust per watt and recovers at 2.5×. 200 gのリンゴで突風を試すシミュレーション](https://raw.githubusercontent.com/kushuel-pixel/kushuel-pixel/main/assets/anti-newton.gif)](https://anti-newton-lab.cream-giant-3354.chatgpt.site/en#gust)

**[Try the simulator](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab-en#case-gust)** · [Follow all 14 experiments](https://anti-newton-lab.cream-giant-3354.chatgpt.site/en)  
**[シミュレーターを試す](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab#case-gust)** · [14通りの試行錯誤をたどる](https://anti-newton-lab.cream-giant-3354.chatgpt.site/)

Same apple, same gust. In this simulation the rig lands at **2.4×** the reference thrust per watt and recovers at **2.5×**. Can you keep it hovering at 50 cm?

同じリンゴ、同じ突風。電力あたりの推力を論文値の **2.4倍から2.5倍** に変えたら、今度は持ち直しました。実機での飛行は未検証です。

<details>
<summary>Why I ended up thinking about hot-air balloons</summary>

A 200 g apple weighs about 1.96 N. The thrusters could deliver 2.53 N. I thought we had it.

> What am I supposed to do with it if it’s still plugged in? 😂

I added a battery. Now even the empty rig was too heavy. A second battery made things worse. With a lighter rig and better batteries and thrusters in the model, it finally rose about 23 cm in ten seconds. That was the empty rig.

Once it could carry the apple, I tried a crosswind. Then, back in still air, I tried battery voltage sag and thruster heating separately. It stayed up each time. With both turned on, it landed with **89% of its battery left**.

So now I’m wondering if we could use the waste heat to fill a balloon. I haven’t tested that part yet.

[Model assumptions and sources](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab-en#sources)

</details>

<details>
<summary>リンゴを浮かせたかったのに、なぜか気球の話になるまで</summary>

「イオン風でリンゴを1個、浮かせられるかな？」と気になって、AIとシミュレーターを作りました。

> コードつけたままでなにに使うの？ｗ

それで電池を積んだら、今度はリンゴを降ろしても浮かない。気がついたら「推進器の熱で気球を膨らませられないか」まで考えてました。だいたいいつもこんな感じですｗ

リンゴは200 g。推力は足りそうに見えたのに、電池と機体も一緒に浮かせるとなると、全然足りない。電池を倍にしてみたら、増えた推力より電池の重さの方が大きい。

機体を軽くして、電池と推進器の性能を上げたと仮定してみました。ようやく10秒で約23 cm浮上。**リンゴはまだ載ってません。**

> そっかーリンゴなんか浮かしてる場合じゃないわ

そこから200 gを載せて浮く条件を探して、今度は横風を吹かせてみました。風を止めて次に試したのが、電池の電圧低下と推進器の発熱。片方ずつなら浮いていられたのに、両方入れたら、電池が約9割残ったまま地面に戻ってきました。

それなら、排熱を気球に使えないかな？

> でもさ・・・使えるものは使わないと浮かないｗ

AIと作った簡易モデルでの計算です。実機での飛行と、排熱を気球に使う案は未検証です。

[モデルの仮定と出典](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab#sources)

</details>

## How I work ｜ AIを使った研究・開発と検証

I rely on AI to read and write English and code. We work in Japanese. I decide what to investigate, what to try next, and which results to use. Sometimes that means asking why a shogi engine changed its move. Sometimes it means getting Lean 4 to check a proof.

**[Research notes in English](https://github.com/kushuel-pixel/kushuel-pixel/blob/main/RESEARCH.md)** · [Shogi experiments](https://github.com/kushuel-pixel/kushuel-pixel/blob/main/RESEARCH.md#shogi) · [Timeline](https://github.com/kushuel-pixel/kushuel-pixel/blob/main/RESEARCH.md#timeline) · [12 ACC submissions](https://github.com/kushuel-pixel/kushuel-pixel/blob/main/RESEARCH.md#andrews-curtis-challenge)

私は英語もプログラムコードも、自力では読み書きできません。AIと日本語で対話しながら、何を調べるか、次に何を試すか、どの結果を採用するかを私が決めています。

**研究テーマ**  
AIを使った仮説の検証と反証、プログラミング言語とコンパイラ、既存ソフトウェアとAIの連携、将棋AIの比較実験、経済シミュレーション。

**公開している記録**

- [研究・開発の活動紹介](https://github.com/kushuel-pixel/ai-development-notes-public) · [活動年表](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/TIMELINE.md)
- [将棋AIの比較実験](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/shogi.md) · 指し手が変わった理由を探り、別の開始局面で強さを再試験
- [ゲームの試作](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/janken.md) · [Path of Buildingの調査](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/pob.md)
- [4×4ライツアウト](https://github.com/kushuel-pixel/lean-lights-out-4x4) · [数学とLean 4による形式検証](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/math.md) · [ACCの研究記録](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/acc.md)

## Paid work and research collaborations

I’m open to paid projects in research, software development, and testing, as well as joint research. I follow interesting questions wherever they lead. So far, that’s taken me into mathematics, programming languages, compilers, and simulations.

**Questions I’d love to explore**

- When do several AI agents do better than one, and how should they divide the work?
- Which parts of research and development can we automate with AI?
- How can we measure an AI system’s performance and verify its results?
- How can we test more ideas with the same computing budget?
- How far can someone take a research project with AI in a field they’re new to?

**Working together**

I’m not a specialist in the fields I explore. I rely on AI for most of the work, including reading and writing code and English. I choose what to investigate, what to try next, and which results to use. If you know the field, I’d be happy to learn from you as we work together.

**Feel free to write in English.** I work in Japanese and use AI to translate written conversations in other languages.

**Email** · [kushuel.labs@gmail.com](mailto:kushuel.labs@gmail.com)

“Could we do this with AI?” is a great way to start a conversation. You can find me on [X (@kushu_Poe)](https://x.com/kushu_Poe).

## お仕事・共同研究について

AIを使って、どこまでのことができるのかに興味があります。

数学、プログラミング言語、コンパイラ、シミュレーションなど、面白そうだと思ったことに分野を問わず挑戦しています。

**特に興味のある研究テーマ**

- AIエージェントの運用と協調
- AIによる研究・開発の自動化
- AIの性能評価と検証方法
- 限られた計算資源での研究効率の向上
- 専門知識を持たない人間とAIによる研究の可能性

**お仕事・共同研究のご相談**

面白そうな課題がありましたら、お気軽にご相談ください。有償の調査・開発・検証や共同研究にも関心があります。

私は各分野の専門家ではありません。コードや英語の読み書きも含め、作業の大部分にAIを活用しています。私は研究の方向性や試す内容、結果の採否を判断しています。

そのため、以下の点をご理解いただける方との活動を希望しています。

- 研究・開発にAIを積極的に使用します。
- やり取りは日本語、またはAI翻訳を利用した文章で行います。
- 専門的な知識については、教えていただきながら取り組むことも歓迎します。

「これ、AIを使ったらできるんじゃないか？」

そんなお話も歓迎です。

**お問い合わせ** · [kushuel.labs@gmail.com](mailto:kushuel.labs@gmail.com)

[X · @kushu_Poe](https://x.com/kushu_Poe) — AI experiments and games, mostly in Japanese. AIで遊んでいて気になったことや、ゲームの話をしていますｗ
