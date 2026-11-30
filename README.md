<p align="left">
  Study in Japan, working on Japanese speech processing phone-level ASR and language acquisition. Teaching Japanese for fun.
</p>

<p align="left">
  <a href="https://rudy-ong.github.io/"><strong>Find my interest and works here!→</strong></a>
  ·
  or here
  <a href="https://huggingface.co/Rudy-Ong">Hugging Face</a>
  ·
  <a href="https://www.linkedin.com/in/rudyong/">LinkedIn</a>
  ·
  <a href="mailto:rudy.ong.95@gmail.com">Email</a>
</p>

---

### 🔊 Vowel devoicing, detected from audio

Japanese high vowels have a habit of going quiet. In 好き *suki* the /u/ sits between two
voiceless consonants and loses its voicing; in です *desu* the final /u/ does the same.
Native speakers do this without noticing. Learners often don't do it at all — and a
recogniser has to account for a vowel that left almost no acoustic trace behind.

**[Japanese Phone ASR — Vowel Devoicing](https://huggingface.co/spaces/Rudy-Ong/ja_vowel_devoicing_detection)**
takes audio and marks, phone by phone, where devoicing actually occurred.

| Context | Example | Typically |
|---|---|---|
| /i/ or /u/ between two voiceless consonants | 好き *suki*, した *shita* | devoiced |
| High vowel word-final after a voiceless consonant | です *desu*, ます *masu* | devoiced |
| Vowel carrying the pitch accent | varies | more likely to keep voicing |
| Kansai and western dialects | — | devoice far less than Tokyo speech |

Devoicing is *mostly* predictable from context and then isn't: it shifts with speaker,
dialect, speech rate and accent placement. So rather than applying rules after the fact, the
model marks it during recognition — devoiced high vowels are upper-cased in the transcript
(`s U k i`), which makes transcription and devoicing detection a single pass instead of two.

---

### 🛠 Building

**[onchou 音調 — pitch-accent & devoicing trainer](https://rudy-ong.github.io/#onchou)** · JavaScript · VOICEVOX Nemo
You read a word inside a short sentence while your pitch is drawn live over a natural model
voice, karaoke-style. Each mora turns green or red. The model voices come from the
**[VOICEVOX Nemo](https://voicevox.hiroshiba.jp/nemo/)** engine: all 1,924 sentences were
rendered once in nine voices, so the app needs no server. Your rises and falls are judged
against the range of every same-gender voice, not one speaker. Recent work:

- **Speech rate 0.25×–1.25×.** On the site the browser stretches the clip and keeps the pitch.
  With the local coach server running, VOICEVOX renders each speed itself (`speedScale`).
  At 0.25× the durations come out exactly 4× and the pitch plan is unchanged.
- **VOICEVOX 0.26 support.** The new Nemo engine labels every talk style `streaming_talk`.
  Without a fix, the coach's voice list came back empty and the coach never appeared,
  with no error shown.
- **Accent-type drill.** You can filter words by accent type (heiban / atamadaka / nakadaka /
  odaka) and combine that with the devoicing drill. The pitch graph shows before you record.
  Takes are recorded only inside the time bar, so the microphone's start-up click no longer
  shifts your first mora.

Everything runs in the browser, so your recording stays on your device.
[Try it →](https://rudy-ong.github.io/onchou/) · original project:
[bagustris/onchou](https://github.com/bagustris/onchou)

**[Flash_Card_App](https://github.com/Rudy-Ong/Flash_Card_App)** · JavaScript
A spaced-repetition flashcard app — the practical counterpart to the language-learning
side of my research interests.

<!-- Add new projects here. One line on what it does, one on why it exists. -->

---

### 🔬 Researching

**[ASR_JA_Vowel_Devoicing](https://github.com/Rudy-Ong/ASR_JA_Vowel_Devoicing)** · Python
Conformer encoder / Transformer decoder seq2seq, trained on JSUT basic5000 with
`phone_level3` transcripts. Training, inference, evaluation and a Gradio demo.

The best configuration reaches **2.65% PER** with **92.6% devoicing F1** on the held-out
split. The result I find most interesting is the trade-off: weighting the devoicing loss
more heavily pushes recall to 95.0% and detection accuracy to 96.2%, but costs both
precision and overall phone error rate. Catching every devoiced vowel and transcribing
cleanly pull in opposite directions.
[Full results table →](https://github.com/Rudy-Ong/ASR_JA_Vowel_Devoicing/blob/main/results.md)

**[Audio-LM_detecting_vowel_devoicing](https://huggingface.co/spaces/Rudy-Ong/jp-vowel_devoicing)**
Fine-tuning pretrain model Qwen2.5 Omni, trained on CSJ core corpus.
Try the demo here, you can utter Japanese and test how model differentiate between voiced and devoiced vowel.
Or just using example to quicktest model.
[the Space](https://huggingface.co/spaces/Rudy-Ong/jp-vowel_devoicing)

---

### 🐍 しりとり — the contribution graph, as a word chain

The snake below eats my contribution squares. Each square it swallows releases a kana, and
those kana spell a **shiritori** chain — the Japanese word game where every word must begin
with the kana the last one ended on: さくら → らくご → ごい.

A snake is a chain; shiritori is a chain. It seemed rude not to.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dist/shiritori-snake-dark.svg">
  <img alt="A snake crawls my GitHub contribution graph, eating squares that release kana spelling a shiritori word chain" src="dist/shiritori-snake.svg">
</picture>

<sub>Words ending in ん never appear — playing one loses the game.</sub>

---

### 📊 By the numbers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dist/stats-dark.svg">
  <img align="left" alt="GitHub statistics" src="dist/stats.svg" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dist/langs-dark.svg">
  <img alt="Most used languages" src="dist/langs.svg" width="49%">
</picture>

<br clear="all">

---

<details>
<summary><strong>How this README builds itself</strong></summary>

<br>

Everything above is generated, committed, and refreshed daily by
[a GitHub Action](.github/workflows/build-profile.yml). Three things made it more
interesting to build than expected:

**GitHub blocks webfonts inside README images.** Kana in an SVG `<text>` element fall back
to whatever the viewer happens to have installed — usually tofu boxes. So every glyph is
pre-converted to a `<path>` outline at build time and committed as
[`data/kana-paths.json`](data/kana-paths.json). The daily build needs no font at all.

**`prefers-reduced-motion` does not reach inside an `<img>`.** When Chrome renders an SVG
loaded as an image, the media query evaluates as `no-preference` regardless of the viewer's
real setting. So the animation runs by default and is switched *off* under `reduce`, never
the other way around — gating it behind `no-preference` would risk it never running at all.

**No pathfinding.** The snake follows a fixed boustrophedon sweep rather than solving for a
route. It is always valid, needs no solver, and reads as deliberate.

The shiritori chain is not hand-ordered either.
[`data/shiritori-words.json`](data/shiritori-words.json) is an unordered pool; a solver
searches it for a long valid chain and asserts the rules at build time, so adding a word can
never quietly break the chain.

The stats cards are generated here too, rather than pulled from `github-readme-stats` —
its public instance is rate-limited, and self-hosting means a service to keep alive. The
whole daily build has zero npm dependencies.

</details>

<details>
<summary><strong>Toolbox</strong></summary>

<br>

**Research** · PyTorch · ASR · Japanese phonetics · phone-level modelling · pitch accent · CAPT

**Building** · Python · JavaScript · Node · Gradio · VOICEVOX · Docker · Git / GitHub Actions

<!-- Trim or extend this to what you actually reach for. -->

</details>

<sub>Kana outlines from <a href="https://fonts.google.com/specimen/M+PLUS+1p">M PLUS 1p</a> (SIL OFL 1.1) — see <a href="assets/OFL.txt">assets/OFL.txt</a>.</sub>
