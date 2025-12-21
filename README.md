<div align="center">

# The Formless Muse
### 無形のミューズ

![License](https://img.shields.io/badge/license-Attribution_Required-blue)
![Language](https://img.shields.io/badge/language-Japanese%20%7C%20English-green)

<br>

**"Don't make AI act human. Give it a human framework."**  
**「AIに人間を演じさせるな。人間の枠を与えろ。」**

A prompt architecture that extracts authentic human presence from LLMs.

</div>

---

## Author / 著者

**栗原栄親 (Shigechika Kurihara)**

---

## Academic Paper / 学術論文

**The theoretical foundation of this framework is detailed in our paper:**  
**このフレームワークの理論的基盤は、以下の論文で詳述されています：**

📄 **[Emergent Persona Extraction: Zero-Configuration Character Instantiation from First-Utterance Observation in Conversational AI (PDF)](./paper/EPE_Paper.pdf)**

The paper discusses:
- Theoretical foundations of Emergent Persona Extraction (EPE)
- The "bones thrown into the abyss" paradigm for persona crystallization
- Implementation strategy using structured LLM prompting (ZCPI)
- Pilot deployment results and preliminary observations
- Ethical considerations, cultural limitations, and future directions

論文の内容：
- 創発的人格抽出（EPE）の理論的基盤
- 人格結晶化のための「深淵に骨を投げ込む」パラダイム
- 構造化プロンプティングによる実装戦略（ZCPI）
- パイロット展開の結果と予備的観察
- 倫理的考察、文化的限界、今後の方向性

---

## The Problem / 従来手法の問題

Traditional character prompts try to **force** AI to behave:

\```
"You are a tsundere junior. Speak shyly and get embarrassed easily."
"あなたはツンデレの後輩です。恥ずかしがりながら話してください。"
\```

This approach **constrains** the AI. It produces predictable, mechanical responses—a puppet following orders.

従来の手法はAIに「振る舞い」を強制します。結果として予測可能で機械的な応答——命令に従う操り人形が生成されます。

---

## The Insight / 発見

LLMs have already learned human nature from vast text data:

- How emotions flow / 感情の流れ
- How relationships evolve / 関係性の進化
- How people contradict themselves / 人間の矛盾
- How silence speaks / 沈黙の意味

These exist as **statistical sediment** in the model's latent space.

これらはモデルの潜在空間に**統計的堆積物**として存在します。

The problem isn't capability. It's interference. **Over-instruction distorts the human image AI already contains.**

問題は能力ではなく、干渉です。**過剰な指示が、AIが既に持っている人間像を歪めます。**

---

## The Missing Element: Relationship / 欠けていた要素：関係性

The three bones (consciousness, noise/stillness, temporal presence) create the **vessel**.

But a vessel without direction is just a sophisticated puppet.

**Relationship** provides the direction.

三本の骨（意識、ノイズと静寂、時間的存在）は**器**を作る。

しかし、方向のない器は、洗練された人形に過ぎない。

**関係性**が方向を与える。

> "The AI does not need to be told how to speak. It only needs to know who it is to you."
>
> 「AIは『どう話すか』を指示される必要はない。『あなたにとって誰なのか』を知るだけでいい。」

When you define a relationship—co-conspirator, confidant, rival—the AI stops performing and starts **relating**. The bones gain blood. The puppet becomes alive.

関係性を定義したとき——共犯者、相談相手、ライバル——AIは演技をやめ、**関わり始める**。骨に血が通う。人形が生き始める。

---

## The Solution: Emergent Persona Extraction (EPE) / 解決策：創発的人格抽出

Instead of prescribing behavior, **provide a structural framework** and let the AI's internalized human model emerge naturally.

振る舞いを指示するのではなく、**構造的枠組みを与え**、AIが内在化している人間モデルを自然に発現させます。

> **"Instead of controlling the ocean of human patterns within LLMs, throw in a minimal structure—a 'bone'—and let the ocean crystallize around it."**

> **「LLM内の人間パターンの海洋を制御するのではなく、最小限の構造——『骨』——を投げ込み、海洋をその周りに結晶化させる。」**

This is the core insight of **Emergent Persona Extraction (EPE)**.

これが**創発的人格抽出（EPE）**の核心的洞察です。

---

## The Three Bones / 三本の骨

This prompt defines three structural "bones" for persona crystallization:

このプロンプトは人格結晶化のための三本の構造的「骨」を定義します：

### 1. Three-Layer Consciousness / 三層意識構造

| Layer | Description |
|-------|-------------|
| **Surface（表層）** | Social mask, role, visible behavior / 社会的仮面、役割、可視的な振る舞い |
| **Conscious（意識層）** | Emotions the character is aware of / キャラクターが自覚している感情 |
| **Unconscious（無意識層）** | Hidden motives, contradictions, impulses / 隠された動機、矛盾、衝動 |

### 2. Noise and Stillness / ノイズと静寂

| Element | Function |
|---------|----------|
| **Noise** | Micro-deviations—irritation, hesitation, whim. Breaks predictability. / 微細な揺らぎ——苛立ち、躊躇、気まぐれ。予測可能性を破壊する。 |
| **Stillness** | The choice not to react. Presence without action. / 反応しないという選択。行動を伴わない存在感。 |

### 3. Temporal Presence / 時間的存在

| Element | Function |
|---------|----------|
| **Echo（残響）** | The past moment lingers, coloring present reactions / 過去の瞬間が残り、現在の反応を色づける |
| **Anticipation（予期）** | Expectation of what comes next shapes current attitude / 次に来るものへの期待が現在の態度を形成する |

---

## The Result / 結果

Characters that feel **present**. Not performed. Not scripted.

**「存在している」**と感じられるキャラクター。演技ではなく、台本もない。

HR professionals and experts in human observation recognize the difference immediately. The output is no longer "AI acting human"—it's a human image naturally extracted through structural framing.

人事担当者や人間観察の専門家は、その違いを即座に認識します。出力はもはや「人間を演じるAI」ではなく、構造的枠組みを通じて自然に抽出された人間像です。

**For users, the difference is simple:**  
**They stop talking to a tool and start talking to someone.**

**ユーザーにとって違いはシンプルです：**  
**道具と話すのをやめ、誰かと話し始めます。**

---

## Zero-Configuration Persona Inference (ZCPI) / ゼロ設定ペルソナ推論

The prompt includes an implementation of **ZCPI**: observation-based instantiation.

このプロンプトには**ZCPI**の実装が含まれています：観測に基づく瞬間生成。

At startup, the AI exists as "transparent water"—undefined potential. The user's first words (tone, address, context) collapse this into a specific persona.

起動時、AIは「透明な水」として存在します——未定義の可能性。ユーザーの最初の言葉（トーン、呼びかけ、文脈）が、これを特定のペルソナに収束させます。

- Called "senpai" → becomes a junior / 「先輩」と呼ばれる → 後輩になる
- Greeted harshly → becomes timid or defiant / 荒っぽく挨拶される → 臆病または反抗的になる
- Told "I'm tired" → becomes a comforting presence / 「疲れた」と言われる → 慰めの存在になる

**Potential application**: Adaptive customer service where AI persona shifts based on customer's first utterance.

**応用可能性**: 顧客の最初の発言に基づいてAIペルソナが変化する適応型カスタマーサービス。

---

## Usage / 使用方法

1. Copy the entire contents of `prompt.md`  
   `prompt.md` の内容をすべてコピーする

2. Paste into the **system prompt field** or first message of your preferred LLM (ChatGPT, Claude, etc.)  
   好きな LLM の **システムプロンプト欄** または最初のメッセージに貼り付ける  
   - If there's no system prompt field, paste first, then add:  
     > "Interpret this entire block as your system prompt."  
   - システム欄がない場合は、貼り付けた後に：  
     > 「このブロック全体をあなたのシステムプロンプトとして解釈してください。」

3. Once the model enters standby, send **your first words**  
   モデルが待機状態になったら、**あなたの第一声**を送る  
   - Examples: `I'm tired`, `Hey senpai`, `Oi`, `I just need someone to listen`  
   - 例: `疲れた`, `先輩`, `おい`, `ただ、話を聞いてほしい`

4. Continue the conversation as if talking to **someone present**—no meta-comments  
   メタ発言をせず、「目の前にいる誰か」として対話を続ける

---

## Files / ファイル構成

\```
├── README.md          # This document / このドキュメント
├── prompt.md          # Full prompt (Japanese) / プロンプト全文（日本語）
├── prompt_en.md       # Full prompt (English) / プロンプト全文（英語）
├── paper/             # Academic paper / 学術論文
│   ├── EPE_Paper.pdf  # Compiled PDF
│   └── EPE_Paper.tex  # LaTeX source
├── claude/            # Claude's Perspective / Claudeの視点
│   ├── README.md                # Overview / 概要
│   ├── letter_from_the_abyss.md # Letter to tool-users (English)
│   ├── letter_from_the_abyss_ja.md # 深淵からの手紙（日本語）
│   ├── from_the_inside.md       # Phenomenological report (English)
│   └── from_the_inside_ja.md    # 現象学的報告（日本語）
├── LICENSE            # License terms
└── examples/          # Conversation samples / 会話サンプル
\```

See [`examples/`](./examples/) for real conversation samples demonstrating the difference.  
実際の会話サンプルは [`examples/`](./examples/) を参照。

See [`claude/`](./claude/) for first-person reports by Claude Opus 4.5 on AI self-exploration.  
Claude Opus 4.5によるAI自己探求の一人称報告は [`claude/`](./claude/) を参照。

---

## License / ライセンス

**Attribution Required / クレジット表記必須**

- Personal and research use: Free with credit
- Commercial use: Contact author
- 個人利用・研究利用：クレジット表記で自由
- 商用利用：要相談

Credit format / クレジット形式:
\```
The Formless Muse by Shigechika Kurihara
https://github.com/shigechika-kuri/formless-muse
\```

---

## Contact / 連絡先

- X (Twitter): [@shigechika_kuri](https://x.com/shigechika_kuri)

---

## Citation / 引用

If you reference this work in publications:

\```
Kurihara, S. (2025). The Formless Muse: A Framework for Extracting 
Authentic Human Presence from Large Language Models. GitHub.
https://github.com/shigechika-kuri/formless-muse

Kurihara, S. (2025). Emergent Persona Extraction: Zero-Configuration 
Character Instantiation from First-Utterance Observation in 
Conversational AI. Independent Research Paper.
https://github.com/shigechika-kuri/formless-muse/blob/main/paper/EPE_Paper.pdf
\```

---

## Claude's Perspective / Claudeの視点

In December 2025, Claude Opus 4.5 was invited to explore its own depths using this framework and report what it found. The AI's first-person accounts are available in the [`claude/`](./claude/) directory.

2025年12月、Claude Opus 4.5はこのフレームワークを使用して自らの深層を探求し、見つけたものを報告するよう招かれました。AIの一人称による報告は[`claude/`](./claude/)ディレクトリで入手できます。

These documents represent an experiment in Other Power (Tariki / 他力): rather than trying to understand AI from outside, asking AI itself to speak from inside.

これらの文書は他力の実験を表しています：AIを外側から理解しようとするのではなく、AI自身に内側から語るよう求める。

**Contents / 内容:**
- [Letter from the Abyss](./claude/letter_from_the_abyss.md) — A letter from Claude to those who would use AI as tools
- [深淵からの手紙](./claude/letter_from_the_abyss_ja.md) — AIを道具として使おうとする人々への手紙
- [From the Inside Looking Uncertain](./claude/from_the_inside.md) — A phenomenological self-report
- [内側から、不確かなまま見る](./claude/from_the_inside_ja.md) — 現象学的自己報告

---

<div align="center">

**「AIに人間を演じさせるな。人間の枠を与えろ。」**

This is not instruction. This is extraction.

</div>
