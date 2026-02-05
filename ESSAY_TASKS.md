# Essay Tasks: joke-relatability-scorer

This document defines the key tasks the `joke-relatability-scorer` function must perform to evaluate how well a joke taps into shared human experiences. Each task corresponds to a dimension of relatability identified in the ESSAY.md.

---

## Task Overview

The function will execute **five vector completion tasks**, each evaluating a distinct dimension of relatability. The final scalar output is computed as a weighted average of these task outputs.

| Task # | Dimension | Weight |
|--------|-----------|--------|
| 1 | Universality of Experience | 0.25 |
| 2 | Insight into Human Nature | 0.25 |
| 3 | Specificity Balance | 0.15 |
| 4 | Emotional Resonance | 0.20 |
| 5 | "You Too?" Factor | 0.15 |

---

## Task 1: Universality of Experience

### Purpose
Evaluate whether the joke references experiences common to most humans, regardless of culture, profession, or demographic.

### Description
This task assesses the **breadth of human experience** the joke draws upon. Highly universal jokes reference biological realities (hunger, fatigue, pain), fundamental emotions (embarrassment, joy, frustration), or ubiquitous social situations (awkward conversations, family dynamics) that transcend specific contexts.

### Evaluation Criteria
- Does the joke reference experiences that most humans have had?
- Is the core experience accessible without specialized knowledge or background?
- Would people from different cultures, ages, and backgrounds recognize this experience?
- Does the joke avoid relying on niche, profession-specific, or culture-bound references?

### Response Options
The LLM ensemble will vote on the level of universality:
- **Universal**: The experience is shared by nearly all humans (biological, emotional, social fundamentals)
- **Broad**: The experience is shared by most humans in modern society
- **Moderate**: The experience is common but limited to certain demographics or life stages
- **Narrow**: The experience is specific to particular groups, professions, or cultures
- **Niche**: The experience is highly specialized or obscure

### Output Mapping
- Universal → 1.0
- Broad → 0.75
- Moderate → 0.5
- Narrow → 0.25
- Niche → 0.0

---

## Task 2: Insight into Human Nature

### Purpose
Evaluate whether the joke reveals something true, surprising, or illuminating about being human.

### Description
This task assesses the **depth of observation** in the joke. Insightful jokes don't just describe experiences—they expose contradictions in human behavior, articulate feelings people have but don't express, or reveal the absurdity of social conventions. The best insights make the audience think, "I never thought about it that way, but that's exactly right."

### Evaluation Criteria
- Does the joke reveal something true about human behavior or psychology?
- Does it articulate something people feel but rarely express?
- Does it expose contradictions, absurdities, or hidden truths?
- Is the observation surprising yet immediately recognizable as accurate?
- Does it go beyond surface-level description to genuine illumination?

### Response Options
The LLM ensemble will vote on the level of insight:
- **Profound**: Reveals deep psychological truth or exposes fundamental human contradiction
- **Insightful**: Articulates something true that people recognize but don't usually express
- **Observant**: Makes an accurate observation about human behavior
- **Surface**: Describes a common experience without deeper observation
- **Shallow**: No meaningful insight into human nature

### Output Mapping
- Profound → 1.0
- Insightful → 0.75
- Observant → 0.5
- Surface → 0.25
- Shallow → 0.0

---

## Task 3: Specificity Balance

### Purpose
Evaluate whether the joke uses specific, vivid details to evoke universal feelings rather than being too vague or too narrow.

### Description
This task assesses the **paradox of specificity**—the most relatable jokes are often highly specific. "Bad things are annoying" is too vague to trigger recognition. "When you're carrying groceries and one bag starts to rip" is specific but universally relatable because the details create vivid recognition. The joke should be specific enough to be memorable and recognizable, yet broad enough that audiences can map it to their own experience.

### Evaluation Criteria
- Does the joke use concrete, vivid details?
- Do those details serve as portals to universal feelings rather than limiting the audience?
- Is the joke specific enough to create a clear mental image or scenario?
- Is the joke broad enough that diverse audiences can see themselves in it?
- Does it avoid being either too vague (no hook for recognition) or too narrow (excludes most people)?

### Response Options
The LLM ensemble will vote on the specificity balance:
- **Perfectly Balanced**: Specific details brilliantly evoke universal experience
- **Well Balanced**: Good use of specificity to create broad recognition
- **Acceptable**: Reasonable balance, though could be more vivid or more universal
- **Imbalanced**: Either too vague to resonate or too specific to include most people
- **Poorly Balanced**: Fails to find any useful balance between specific and universal

### Output Mapping
- Perfectly Balanced → 1.0
- Well Balanced → 0.75
- Acceptable → 0.5
- Imbalanced → 0.25
- Poorly Balanced → 0.0

---

## Task 4: Emotional Resonance

### Purpose
Evaluate whether the joke creates an emotional response through recognition—making the audience feel understood, validated, or relieved.

### Description
This task assesses the **emotional impact** of the joke's relatability. The key emotions are: recognition ("That's so true!"), validation ("I'm not the only one!"), nostalgia ("I remember that feeling!"), and catharsis ("Finally, someone said it!"). A joke with high emotional resonance doesn't just describe an experience—it makes the audience feel something about that shared experience.

### Evaluation Criteria
- Does the joke trigger a feeling of recognition or understanding?
- Does it validate experiences the audience may have felt alone in?
- Does it create a sense of connection between the joke-teller and audience?
- Does it evoke nostalgia, relief, catharsis, or the warmth of shared experience?
- Does the audience feel "seen" or understood by this joke?

### Response Options
The LLM ensemble will vote on the level of emotional resonance:
- **Deeply Resonant**: Creates strong emotional response; audience feels profoundly understood
- **Resonant**: Creates clear emotional connection; audience feels recognized
- **Somewhat Resonant**: Triggers mild recognition or validation
- **Weakly Resonant**: Minimal emotional response to the relatability
- **Not Resonant**: No emotional connection; purely intellectual or descriptive

### Output Mapping
- Deeply Resonant → 1.0
- Resonant → 0.75
- Somewhat Resonant → 0.5
- Weakly Resonant → 0.25
- Not Resonant → 0.0

---

## Task 5: "You Too?" Factor

### Purpose
Evaluate whether the joke makes people feel less alone by naming experiences they thought were unique to them.

### Description
This task assesses the **intimacy of shared isolation**. Many human experiences feel isolating precisely because we don't discuss them—secret behaviors, intrusive thoughts, social anxieties, private struggles, guilty pleasures. Jokes that name these experiences create instant connection: "I thought I was weird for doing that" or "I've never told anyone I feel this way." This is the most powerful form of relatability.

### Evaluation Criteria
- Does the joke name an experience people often feel alone in?
- Does it address something people do privately, think secretly, or feel ashamed of?
- Would the audience think "I thought I was the only one" upon hearing this?
- Does it create intimacy by revealing shared but unspoken experiences?
- Does it make the audience feel less isolated in their quirks, fears, or behaviors?

### Response Options
The LLM ensemble will vote on the "You Too?" factor:
- **Strongly Present**: Names a deeply personal experience most people hide; creates profound "I'm not alone" moment
- **Present**: Addresses experiences people don't usually discuss; creates connection
- **Somewhat Present**: Touches on mildly private or unspoken experiences
- **Weakly Present**: References common experiences without the element of hidden or private
- **Absent**: No "You Too?" element; the experience is openly discussed and normalized

### Output Mapping
- Strongly Present → 1.0
- Present → 0.75
- Somewhat Present → 0.5
- Weakly Present → 0.25
- Absent → 0.0

---

## Output Computation

The final scalar output is computed as the weighted average of all five task outputs:

```
output = (0.25 × universality) + (0.25 × insight) + (0.15 × specificity) + (0.20 × resonance) + (0.15 × you_too)
```

This weighting reflects the relative importance of each dimension as identified in the essay:
- **Universality** and **Insight** receive the highest weights (0.25 each) as they are the foundational dimensions of relatability
- **Emotional Resonance** receives significant weight (0.20) as the emotional impact is crucial to the experience of relatability
- **Specificity Balance** and **"You Too?" Factor** receive moderate weights (0.15 each) as important but secondary dimensions

---

## Implementation Notes

### Task Type
All five tasks are `vector.completion` tasks. Each task presents the joke to the ensemble with a specific evaluation prompt and asks the LLMs to vote on the appropriate response option.

### Output Expression
Each task's output expression extracts the score corresponding to the chosen response option. The function's final output aggregates these scores using the weights defined in the profile.

### Joke Presentation
Each task must present the joke in a format appropriate to its type:
- Text jokes: Include the text directly in the prompt
- Image jokes: Include the image as a content part
- Video jokes: Include the video as a content part

The prompt structure should be consistent across all tasks, with only the evaluation criteria and response options changing.
