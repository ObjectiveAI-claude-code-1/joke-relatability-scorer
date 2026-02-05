# joke-relatability-scorer

An ObjectiveAI Function that scores how well a joke taps into shared human experiences.

## Overview

This function evaluates jokes (text, image, or video) based on their relatability - the degree to which they reference common experiences, provide genuine insight, and resonate with a broad audience.

## Input Schema

```json
{
  "joke": string | image | video
}
```

The function accepts:
- **Text jokes**: One-liners, stories, observational humor, etc.
- **Image jokes**: Memes, comic strips, screenshots, etc.
- **Video jokes**: Stand-up clips, sketches, TikToks, etc.

## Output

Returns a scalar score between 0 and 1:
- **1.0**: Universally relatable - taps into experiences shared by nearly all humans
- **0.0**: Not relatable - fails to connect with shared human experience

## Evaluation Criteria

The function evaluates jokes across five dimensions:

1. **Universality of Experience** - Does the joke reference experiences common to most humans regardless of culture, profession, age, or background?

2. **Insight into Human Nature** - Does the joke reveal something true, surprising, or illuminating about being human?

3. **Specificity Balance** - Does the joke use specific, vivid details to evoke universal feelings rather than being too vague or too narrow?

4. **Emotional Resonance** - Does the joke create an emotional response through recognition, making the audience feel understood or connected?

5. **"You Too?" Factor** - Does the joke name experiences people often feel alone in, creating intimacy through shared but unspoken experiences?

## Usage

```typescript
import { evaluate } from 'objectiveai';

const result = await evaluate('joke-relatability-scorer', {
  joke: "I hate it when I'm making a milkshake and boys just show up in my yard."
});

console.log(result.score); // 0.0 - 1.0
```

## License

MIT
