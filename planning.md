# TakeMeter — Planning Document

## Community

r/NBA is a high-volume basketball community where discussions range from stat-driven insights to bold, unsubstantiated opinions to pure emotional reactions, as well as some mixes of these components. These distinctions reflect how the community itself evaluates discourse quality, and the timing around the 2026 NBA finals and the upcoming NBA Draft makes all three label types naturally abundant and easy to source. The community is a strong fit for a classification task because the variance in post quality is high (especially in the current timeframe), the volume ensures 200+ examples are easy to collect, and the label distinctions are ones that regular community members would recognize and care about.

---

## Labels

**analysis** — The post makes a structured point backed by specific, verifiable information: statistics, historical comparisons, play-by-play observations, or tactical reasoning. The claim could be checked or challenged by someone with access to the same information.

Examples:
- "Champagnie was undrafted out of college and is playing 20 minutes a game in the WCF on league minimum. That's an insane value proposition for the Spurs."
- "Brunson's clutch usage rate was 53.3% across the Finals — the highest for any guard in a Finals in at least 15 years. That's not luck, that's a guy who demands the ball when it matters."

**hot_take** — A bold, confident opinion stated without supporting evidence. The claim may be provocative or contrarian, but the post asserts rather than argues. Evidence, if present, is vague or decorative rather than genuinely reasoned.

Examples:
- "Better than the 96 Bulls they said. Better than the 2017 Warriors. They ain't even better than the 1996 Sonics."
- "perhaps we shouldn't be calling teams a dynasty after 1 chip lol"

**reaction** — An immediate emotional response to a specific event or outcome. Little to no argument — the post is expressing a feeling in the moment. May use hyperbole, memes, or celebratory/frustrated language as its primary content.

Examples:
- "THE SPURS HAVE ACTUALLY DONE IT, BASKETBALL IS SAVED"
- "The f*ck you dunk at the end was so cathartic and I don't even like the Spurs"

---

## Hard Edge Cases

**Primary edge case — emotional post with thin reasoning attached:**

> "Deaaron Fox is absolute hot garbage, the Spurs need a veteran point guard and he did not play that role, what a stupid move by him in game 4"

This post touches all three labels. The language ("absolute hot garbage") is raw and emotional, suggesting reaction. The role critique ("the Spurs needed a veteran point guard") has the shape of analysis. The confident dismissal without evidence suggests hot_take.

**Decision rule:** If a post's primary content is emotional venting and any reasoning present is a single unsupported claim used to justify the emotion rather than the post's structural focus, label it `reaction`. If the reasoning is the backbone of the post — even if delivered with heated language — label it `analysis` or `hot_take` depending on whether evidence is present. The Fox post leans `reaction` because the emotional language is doing the heavy lifting and the role critique is bolted on as justification, not as the point itself. The supplied analysis isn't specific enough to make the post have any significant analytical value

**Secondary edge case — factual observation delivered emotionally:**

> "Champagnie played like a 2nd overall pick more than the actual 2nd overall pick in Chet"

This reads like a hot_take but contains an implicit analytical claim about draft value and performance expectations. Contrast with: "Champagnie was undrafted out of college and is playing 20 minutes a game in the WCF making league minimum" — which is `analysis` because it cites specific verifiable facts even though the tone is surprised/emotional.

**Decision rule:** If specific verifiable facts are present and do the work of supporting the claim, label `analysis` even if the tone is emotional. If the claim is comparative or opinionated but unsupported by specific enough analysis, label as `hot_take`.

---

## Data Collection Plan

**Source:**
r/nba Playoffs/Finals recap/reaction megathreads (Knicks win, Game 5 thread, series recap, etc.)
    - Debate threads
    - 2026 NBA Draft prospect discussion threads
    - Early offseason trade rumor threads

Threads:
- https://www.reddit.com/r/nba/comments/1tsj30o/the_oklahoma_city_thunder_have_been_eliminated/
- https://www.reddit.com/r/nba/comments/1u5oa2v/jalen_brunson_when_asked_if_leaving_113m_on_the/
- https://www.reddit.com/r/nba/comments/1uct5yo/charania_breaking_trae_young_intends_to_sign_a/
- https://www.reddit.com/r/nba/comments/1uclsmz/charania_breaking_university_of_michigan_coach/
- https://www.reddit.com/r/nba/comments/1ucixxd/windhorst_the_boston_celtics_have_firmly_put/
- https://www.reddit.com/r/nba/comments/1u5a7if/post_game_thread_the_new_york_knicks_41_become/

**Target distribution:** ~70 examples per label (analysis / hot_take / reaction) for a balanced 210-example dataset. Reaction comments are the easiest to find in game threads; analysis comments are more common in dedicated discussion posts. Draft threads will naturally surface more analysis; game threads will naturally surface more reaction. Hot takes will likely be evenly distributed amongst draft and game threads.

**If a label is underrepresented after 150 examples:** actively seek out threads where that label type is more common. If `analysis` is thin, pull from film breakdown posts or stat-heavy discussion threads. If `reaction` is thin (unlikely), pull from live game threads, and threads that are reactions to something that immediately happened (a draft rumor, a contract announcement)

**Collection method:** Manual copy-paste into a CSV with columns: `text`, `label`, `notes`. Will optionally use LLM pre-labeling on batches of 20-30 with full review of every pre-assigned label before committing.

**Target total:** 210 examples (buffer above the 200 minimum to account for any examples dropped during cleaning).

---

## Evaluation Metrics

**Primary metric: per-class F1**
Accuracy alone is insufficient because it doesn't reveal which label the model struggles with. F1 per class (harmonic mean of precision and recall) shows whether the model is learning all three distinctions or collapsing toward a majority class.

**Secondary metric: confusion matrix**
Shows which label pairs the model confuses and in which direction — essential for understanding whether errors are systematic (e.g. consistently labeling reaction as hot_take) or random.

**Baseline comparison: zero-shot Groq accuracy**
Establishes whether fine-tuning actually helped. A random guesser gets ~33% on a 3-class task — the baseline should meaningfully exceed this, and the fine-tuned model should meaningfully exceed the baseline.

**What I'll look for:**
- Per-class F1 ≥ 0.70 across all three labels as a minimum acceptable threshold
- Fine-tuned model outperforming baseline by a meaningful margin (>5 percentage points)
- No single label with F1 ≈ 0 (which would indicate a boundary the model completely failed to learn)

---

## Definition of Success

The classifier is genuinely useful if it can correctly identify all three discourse types at a level that would be meaningful in a real community tool — a browser extension or moderation assistant that flags low-quality posts. Concretely: per-class F1 ≥ 0.65 across all labels, overall accuracy ≥ 0.70, and meaningful improvement over the zero-shot baseline. If the fine-tuned model only matches or barely exceeds the baseline, that's a signal that the labels are either too easy (baseline already captures them) or too noisy (fine-tuning couldn't find a consistent signal).

---

## AI Tool Plan

**Label stress-testing (M1-M2):**
Give Claude the three label definitions and edge case descriptions and ask it to generate 10 posts that sit at the boundary between two labels. If it produces posts I can't classify cleanly using my decision rules, I'll tighten the definitions before annotating 200 examples. This is cheaper to fix now than after annotation.

**Annotation assistance (M3):**
Optionally use Groq (llama-3.3-70b-versatile) to pre-label batches of 20-30 examples using my label definitions as the prompt. I will review and correct every pre-assigned label. All pre-labeled examples will be disclosed in the AI usage section of the README.

**Failure analysis (M6):**
After fine-tuning, paste the list of wrong predictions into Claude and ask it to identify common patterns, like similar post length, sarcasm, specific label pairs being confused, short or low-information posts. I'll verify any identified patterns by re-reading the examples myself before writing up the evaluation report.
