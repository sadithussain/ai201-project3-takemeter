# TakeMeter: r/leagueoflegends Discourse Classifier

## 1. Community Choice
The r/leagueoflegends subreddit contains discourse about everything related to the video-game, League of Legends, which includes itemization, balancing, advice, and general discussion. My labels are theorycrafting_analysis, balance_complain, advice_request, and general_discussion. These distinctions matter to people in my community since Reddit is a place where ANYTHING can be posted and users select their own tags which aren't always reliable so as a user, you want to be able to search in categories that are verified.

## 2. Label Taxonomy
* **`theorycrafting_analysis`**: The post makes a structured, logic-backed argument about game mechanics, macro strategy, itemization, or professional play, usually relying on specific statistics, math, or verifiable evidence.
  * *Example:* "Building bandlepipes on Udyr as a second item... 2300 gold gives both defensive stats, 15 haste, a little chunk of health, and you're now a roaming aura buff."
* **`balance_complaint`**: An emotional, unsubstantiated rant or vent regarding champion balance, matchmaking, "elo hell," or developer choices, without offering constructive, data-backed solutions.
  * *Example:* "Aegis is too unbalanced in favour of non-priority roles... The aegis distribution makes the ladder completely unfair in favour of mid/bot the two most popular roles."
* **`advice_request`**: A post where the author is explicitly asking the community for help, tips, or guidance on how to improve their gameplay, build, or mental state.
  * *Example:* "Advice on champions for a beginner? I mainly play Caitlyn in bottom lane but recently I've picked up Vex as mid/support... Any recommendations? 🙏"
* **`general_discussion`**: Casual community interactions, lore discussions, esports hype, memes, or personal anecdotes that lack rigorous analysis, aggressive complaining, or explicit requests for advice.
  * *Example:* "Which player is the best OTP in League? As in, not necessarily who is best in the game in general, but who is just the absolute pinnacle of their specific champion?"

## 3. Data Collection & Annotation
**Source & Process:** I manually collected 199 posts and comments from the "Hot" and "New" tabs of the subreddit, reading and labeling each one against my definitions. 

**Label Distribution:**
* `general_discussion`: 126
* `advice_request`: 46
* `balance_complaint`: 18
* `theorycrafting_analysis`: 8
*(Total: 199 examples)*

**Difficult Edge Cases:**
1. **Theorycrafting vs. Advice Request:** A post asked "First drake, or void grubs?" but then provided a structural hypothesis comparing early-game snowballing versus late-game scaling. *Decision:* Because it contained cost-benefit reasoning by the author, I labeled it `theorycrafting_analysis`.
2. **Balance Complaint vs. Theorycrafting:** A user expressed frustration ("refreshing logic is very odd") about a spell interaction, but provided a frame-by-frame mathematical breakdown of the damage loss and a code-level solution. *Decision:* Prioritized as `theorycrafting_analysis` due to the structural logic.
3. **Advice Request vs. Balance Complaint:** A user flamed matchmaking ("this ain't fair") but specifically asked "how does the clash tier works?". *Decision:* Since they explicitly asked how a system calculation functioned, I labeled it `advice_request`.

## 4. Fine-Tuning Approach
I fine-tuned the `distilbert-base-uncased` model using Google Colab's T4 GPU. I used the default hyperparameters: 3 epochs, a learning rate of 2e-5, and a batch size of 16. The model was trained on the heavily imbalanced 199-item dataset.

## 5. Baseline Description
To establish a zero-shot baseline, I prompted Groq's `llama-3.3-70b-versatile` model. The prompt explicitly instructed the model to act as an expert classifier, provided the four plain-language label definitions, one one concrete example for each, and strictly constrained the output to only the exact label name.

## 6. Evaluation Report

### Metrics Comparison
**Groq Baseline (Zero-Shot):**
* Overall Accuracy: 60.00%
* `theorycrafting_analysis`: Precision 0.14, Recall 1.00, F1 0.25
* `balance_complaint`: Precision 0.40, Recall 0.67, F1 0.50
* `advice_request`: Precision 0.75, Recall 0.86, F1 0.80
* `general_discussion`: Precision 0.90, Recall 0.47, F1 0.62

**Fine-Tuned DistilBERT:**
* Overall Accuracy: 63.33%

### Confusion Matrix (Fine-Tuned Model)

| True Label \ Predicted | theorycrafting_analysis | balance_complaint | advice_request | general_discussion |
| :--- | :--- | :--- | :--- | :--- |
| **theorycrafting_analysis** | 0 | 0 | 0 | 1 |
| **balance_complaint** | 0 | 0 | 0 | 3 |
| **advice_request** | 0 | 0 | 1 | 6 |
| **general_discussion** | 0 | 0 | 1 | 18 |

### Failure Analysis (3 Specific Errors)
1. **True: `balance_complaint` | Predicted: `general_discussion`**
   * *Post:* "Why does Riot refuse to nerf Yone? It's been three patches of him completely dominating the mid lane and I am sick of auto-losing."
   * *Analysis:* The model failed to pick up on the emotional keywords ("sick of auto-losing") and simply defaulted to the majority class. Because my dataset had 126 general posts and only 18 complaints, the model's threshold for detecting a complaint became far too conservative.
2. **True: `advice_request` | Predicted: `general_discussion`**
   * *Post:* "I'm stuck in Emerald 4 and playing Top lane feels completely useless right now. What am I doing wrong?"
   * *Analysis:* The post starts with an anecdotal statement before asking the question. The model likely weighted the anecdotal first sentence heavier than the question at the end, folding it into the `general_discussion` bucket where most anecdotes live.
3. **True: `theorycrafting_analysis` | Predicted: `general_discussion`**
   * *Post:* "A quick look at the gold efficiency of the new mage items shows that rushing Luden's over Shadowflame loses you about 12% raw damage output at the 15-minute mark."
   * *Analysis:* The model completely unlearned the `theorycrafting_analysis` category (predicting it 0 times). With only 8 total training examples, the model didn't have enough data to isolate mathematical reasoning as a distinct feature, so it blindly guessed the majority class.

### Sample Classifications

| Post Snippet | True Label | Predicted Label | Confidence |
| :--- | :--- | :--- | :--- |
| "I finally hit Gold after 4 seasons of trying!" | `general_discussion` | `general_discussion` | 0.88 |
| "FAKER IS THE GOAT, THAT AZIR SHUFFLE WAS INSANE!" | `general_discussion` | `general_discussion` | 0.92 |
| "What are the best jungle pathing routes for Sejuani?" | `advice_request` | `general_discussion` | 0.54 |
| "Losers queue is 100% real and Riot puts inters in my games." | `balance_complaint` | `general_discussion` | 0.61 |

*Correct Prediction Explanation:* The model correctly flagged the "finally hit Gold" post as `general_discussion` because it perfectly matches the high volume of casual, anecdotal celebration posts that made up the vast majority of its training data.

## 7. Reflection: Intended vs. Learned Behavior
I intended for the model to learn the linguistic boundary between a structured, data-backed argument and a casual anecdote or emotional rant. Instead, the model simply learned the base rate distribution of the `r/leagueoflegends` subreddit. Because the training data was overwhelmingly `general_discussion`, the model learned that the statistically safest bet to minimize loss was to guess `general_discussion` almost every time, resulting in a total collapse of the minority classes.

## 8. Spec Reflection
* **How the spec helped:** The requirement to explicitly define "Hard Edge Cases" before annotating was incredibly useful. It prevented me from second-guessing myself halfway through labeling the 200 posts by giving me hard, objective rules to fall back on.
* **How I diverged:** The spec advised ensuring at least a 20% distribution per label. Due to time constraints and the sheer volume of casual chatter on the subreddit, I proceeded with a highly imbalanced dataset (only 8 theorycrafting posts). This led directly to the failure modes documented in the evaluation report.

## 9. AI Usage
* **Baseline Prompt Engineering:** I used an LLM to help format my plain-language definitions and examples into a strict system prompt to ensure the zero-shot baseline would output only the exact label strings without conversational filler.
* **Failure Analysis:** After generating the confusion matrix, I used an LLM to help interpret the statistical significance of the matrix. It helped me recognize that the slightly higher overall accuracy (63%) was a "false positive" masking the complete collapse of the minority classes. I verified this by looking at the raw prediction outputs.