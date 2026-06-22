# TakeMeter Discourse Quality Classifier for r/nba

## Overview

TakeMeter is a fine-tuned text classifier that evaluates discussions in r/nba. Given a post or comment, it assigns one of three labels: `analysis`, `hot_take`, or `reaction`. The classifier was fine-tuned on 200 manually annotated r/nba examples using DistilBERT, and compared against a zero-shot Groq baseline.

---

## Community

r/NBA is a high-volume basketball community where discussions range from stat-driven insights to bold, unsubstantiated opinions to pure emotional reactions, as well as some mixes of these components. These distinctions reflect how the community itself evaluates discourse quality, and the timing around the 2026 NBA finals and the upcoming NBA Draft makes all three label types naturally abundant and easy to source. The community is a strong fit for a classification task because the variance in post quality is high (especially in the current timeframe), the volume ensures 200+ examples are easy to collect, and the label distinctions are ones that regular community members would recognize and care about.

---

## Label Taxonomy

| Label | Definition | Example |
|-------|-----------|---------|
| `analysis` | The post makes a structured point backed by specific, verifiable information, such as statistics, historical comparisons, play-by-play observations, or tactical reasoning. The claim could be checked or challenged by someone with access to the same information. | "Brunson's clutch usage rate was 53.3% across the Finals, the highest for any guard in a Finals in at least 15 years." |
| `hot_take` | A bold, confident opinion stated without supporting evidence. The post asserts rather than argues. Evidence, if present, is vague or decorative rather than genuinely reasoned. | "Better than the 96 Bulls they said. They ain't even better than the 1996 Sonics." |
| `reaction` | An immediate emotional response to a specific event or outcome. Little to no argument, the post is expressing a feeling in the moment. May use hyperbole, memes, or celebratory/frustrated language as its primary content. | "THE SPURS HAVE ACTUALLY DONE IT, BASKETBALL IS SAVED" |

---

## Data Collection

**Source:** r/NBA threads, which were on the following topics
- Reaction thread on the Oklahoma City Thunder being eliminated from the playoffs
- Commentary thread on Jalen Brunson taking a $113M paycut and its impact on the Knicks championship win
- Breaking news on Trae Young x Washington Wizards contract terms
- Breaking news on UMich coach becoming the new coach of the Dallas Mavericks
- Trade news/rumors around the Boston Celtics, Jaylen Brown, and Giannis Antetokounmpo
- Post-game thread after the last game of the NBA finals, where the Knicks won the championship

**Collection method:** Manual copy-paste into a CSV with columns: `text` and `label`. Labels were assigned manually with reference to the decision rules in planning.md. Claude was used to cross-check a subset of labels during annotation, but every pre-assigned label was reviewed and corrected before committing.

**Label distribution:**

| Label | Count |
|-------|-------|
| analysis | 64 |
| hot_take | 70 |
| reaction | 66 |
| **Total** | **200** |

**Train / val / test split:** 70% / 15% / 15%, stratified by label (140 / 30 / 30).

---

## Difficult Annotation Examples

**Example 1:**
> "Deaaron Fox is absolute hot garbage, the Spurs need a veteran point guard and he did not play that role, what a stupid move by him in game 4"

Could be `reaction` (emotional language, venting), `hot_take` (confident claim), or `analysis` (role-based critique with game reference). Labeled **reaction**: the emotional language does the heavy lifting and the role critique is bolted on as justification rather than the structural focus of the post. Decision rule: if emotional venting is primary and any reasoning present is used to justify the feeling rather than make the point, label reaction.

**Example 2:**
> "I'm super happy for Jalen Brunson but don't like that this is a talking point. Now you'll have GMs negotiating with players saying 'Jalen Brunson took less, you can't take less?' Regardless of whether these owners have any intention of competing that's how they'll spin this."

Could be `reaction` (fan frustration about a narrative) or `analysis` (structural argument about labor dynamics). Labeled **analysis**: the post makes a specific structural argument about how this contract sets a precedent GMs will exploit in future negotiations. The reasoning is the backbone of the post, not the emotion. Decision rule: if the post is explaining a mechanism or consequence with a logical structure someone could engage with, label analysis even if the tone is frustrated.

**Example 3:**
> "Fox going 3-15 and still continuing to run the offense through him in the final 5 minutes of the game while his backup is on fire is the most predictable yet still devastating result of this game"

Could be `analysis` (specific stat cited, specific game situation) or `reaction` (emotional venting about a coaching decision). Labeled **reaction**: the 3-15 stat is used to amplify frustration rather than build an argument. The post is expressing devastation about a result, not making a structured point about coaching. Decision rule: if a specific stat appears but functions as emotional emphasis rather than evidence for a claim, label reaction not analysis.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` 

**Training setup:**
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16
- Warmup steps: 50
- Weight decay: 0.01
- Trained on Google Colab T4 GPU

**Hyperparameter decision:** Kept the default 3 epochs rather than increasing, because with only 200 examples additional epochs risk overfitting. The validation loss was already plateauing by epoch 3 (1.082) with no meaningful accuracy gain, suggesting the model had extracted most available signal from the training data.

---

## Baseline

**Model:** Groq llama-3.3-70b-versatile, zero-shot

**Prompt used:**
```
You are classifying posts from r/nba.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured point backed by specific, verifiable 
information — statistics, historical comparisons, play-by-play observations, 
or tactical reasoning.
Example: "Brunson's clutch usage rate was 53.3% across the Finals — the 
highest for any guard in a Finals in at least 15 years."

hot_take: A bold, confident opinion stated without supporting evidence. 
The post asserts rather than argues.
Example: "Better than the 96 Bulls they said. They ain't even better than 
the 1996 Sonics."

reaction: An immediate emotional response to a specific event or outcome. 
Little to no argument.
Example: "THE SPURS HAVE ACTUALLY DONE IT, BASKETBALL IS SAVED"

Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
analysis
hot_take
reaction
```

---

## Evaluation Report

**Summary:** The fine-tuned DistilBERT model achieved **53.3%** accuracy on the test set, compared to **56.7%** accuracy for the zero-shot Groq baseline, with a regression of 3.3 percentage points. This indicates that fine-tuning on 200 examples did not meaningfully improve over the zero-shot LLM, and in fact performed ever-so-slightly worse. Per-class F1 ranged from .46 (reaction) to .6 (analysis), with the model collapsing toward `hot_take` as the default prediction in boundary cases. The reaction/hot_take boundary was the primary failure point (as demonstrated later in the wrong prediction analysis), accounting for the majority of misclassifications.

### Overall Accuracy

| Model | Accuracy |
|-------|---------|
| Zero-shot baseline (Groq) | 0.567 |
| Fine-tuned DistilBERT | 0.533 |
| Improvement | -0.033 (regression) |

### Per-Class Metrics: Fine-Tuned Model

| Label | Precision | Recall | F1 |
|-------|-----------|--------|-----|
| analysis | 0.60 | 0.60 | 0.60 |
| hot_take | 0.41 | 0.70 | 0.52 |
| reaction | 1.00 | 0.30 | 0.46 |

### Per-Class Metrics: Baseline

| Label | Precision | Recall | F1 |
|-------|-----------|--------|-----|
| analysis | 0.58 | 0.70 | 0.64 |
| hot_take | 0.60 | 0.60 | 0.60 |
| reaction | 0.50 | 0.40 | 0.44 |

### Confusion Matrix: Fine-Tuned Model

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|--|---------------------|---------------------|---------------------|
| **True: analysis** | 6 | 4 | 0 |
| **True: hot_take** | 3 | 7 | 0 |
| **True: reaction** | 1 | 6 | 3 |

### Wrong Predictions Analysis

**Wrong prediction #1:**
> "Champagnie was Undrafted out of college and he is playing like 20 minutes a game in the WCF making league minimum money."

- True label: analysis
- Predicted: hot_take (confidence: 0.37)
- Why it failed: This post cites specific verifiable facts (undrafted, 20 minutes, league minimum) that make it analysis under our taxonomy. However the model predicted hot_take, likely because the post is short and assertive in tone, which the model learned to associate with hot_take. The model picked up on surface delivery rather than whether specific facts were doing argumentative work.

**Wrong prediction #2:**
> "THIS WILL BE THE WORST DECISION IN THE HISTORY OF THE BOSTON CELTICS."

- True label: reaction
- Predicted: hot_take (confidence: 0.39)
- Why it failed: This is pure emotional hyperbole, a reaction to a trade rumor, but the model predicted hot_take because the post is making a bold comparative claim ("worst decision in history"). The model couldn't distinguish between emotional outburst and confident assertion, both of which use superlative language. This is a core reaction/hot_take boundary failure.

**Wrong prediction #3:**
> "Fox going 3-15 and still continuing to run the offense through him in the final 5 minutes of the game while his backup is on fire is the most predictable yet still devastating result of this game"

- True label: reaction
- Predicted: analysis (confidence: 0.38)
- Why it failed: This post contains a specific stat (Fox 3-15) and a specific game situation reference, which the model associated with analysis. But the post is emotionally venting about a coaching decision, the stat is used to amplify the frustration, not to make a structured argument. The model latched onto surface signals (numbers, specific game reference) rather than the emotional register of the post.

### Sample Classifications

| Post (truncated) | True label | Predicted | Confidence |
|-----------------|------------|-----------|------------|
| "Brunson's clutch usage rate was 53.3% across the Finals..." | analysis | analysis | 0.71 |
| "Better than the 96 Bulls they said. They ain't even better than the 1996 Sonics" | hot_take | hot_take | 0.65 |
| "THE SPURS HAVE ACTUALLY DONE IT, BASKETBALL IS SAVED" | reaction | reaction | 0.58 |
| "Champagnie was Undrafted out of college and he is playing like 20 minutes..." | analysis | hot_take | 0.37 |
| "THIS WILL BE THE WORST DECISION IN THE HISTORY OF THE BOSTON CELTICS." | reaction | hot_take | 0.39 |

**Correct prediction explained:** The model correctly identified "Better than the 96 Bulls they said. They ain't even better than the 1996 Sonics" as hot_take, as the comparative historical claim with no supporting evidence is a prototypical example of the label, and the model's 0.65 confidence reflects that this boundary was learned relatively well.

---

## Reflection: What the Model Learned vs. What I Intended

The model learned surface vocabulary and structural patternsshort assertive posts predicted as hot_take, posts with numbers predicted as analysis, rather than the underlying intent distinction the taxonomy captures. What it missed is that analysis vs hot_take vs reaction is fundamentally about *why* something is being said and whether the reasoning does real work, not what words or signals appear on the surface. The model collapsed toward hot_take as a default in a majority of boundary cases, because hot_take sits semantically between the other two labels and 200 examples wasn't sufficient for DistilBERT to learn the subtler framing-based distinctions. The zero-shot LLM outperformed the fine-tuned model because large language models already understand intent and framing from pretraining, whereas DistilBERT needed labeled examples to learn boundaries that are fundamentally about communicative intent rather than vocabulary.

---

## Spec Reflection

**One way the spec helped:**
Writing the label definitions and decision rules in planning.md before annotating forced me to confront the hard cases early. The Fox post edge case in particular helped me establish the reaction/hot_take decision rule before seeing 200 examples of it. Without that upfront design, I would have applied the labels inconsistently across the annotation session, which would have made the model's learning task even harder.

**One way implementation diverged:**
I anticipated using LLM pre-labeling more heavily than I ended up doing. After testing it on the first two batches and finding the LLM got roughly 50-60% of labels right, requiring corrections almost as frequently as just labeling manually, so I switched to fully manual annotation for the remainder. The error patterns were consistent enough that reviewing LLM output wasn't meaningfully faster than just reading and labeling directly.

---

## AI Usage

**Instance 1:**
- What I gave the AI: My three label definitions and edge case descriptions during the annotation process, asking Claude to cross-check batches of labeled examples and flag any that seemed mislabeled.
- What it produced: Flagged a few systematic misclassifications, particularly short factual posts I had labeled as hot_take that Claude argued were analysis, and emotional posts with thin reasoning I had labeled as analysis that Claude argued were reaction.
- What I changed or overrode: Used Claude's flags as a second opinion rather than a ground truth, and reviewed each flagged example against my decision rules and corrected approximately 10-15 labels where I agreed the original assignment was wrong. Kept my original label in cases where I disagreed with Claude's reasoning.

**Instance 2:**
- What I gave the AI: The full list of 14 wrong predictions from the fine-tuned model, asked Claude to identify common patterns in why the model got them wrong.
- What it produced: Identified four patterns: model defaulting to hot_take, reaction posts with any claim-like content misclassified, short analysis posts misclassified due to assertive tone, and analytical-sounding hot_takes/reactions confusing the model in both directions.
- What I changed or overrode: Verified each pattern by re-reading the wrong predictions myself. Confirmed all four patterns were genuine. Added the observation that all wrong predictions had confidence scores between 0.35-0.39, indicating the model was essentially guessing rather than making confident learned decisions, a pattern Claude didn't explicitly flag but that was clear from the data.