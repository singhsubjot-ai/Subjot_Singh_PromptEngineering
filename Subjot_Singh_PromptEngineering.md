# Prompt Engineering Portfolio

Name: Subjot Singh
Date: June 6, 2026
LLM Used: ChatGPT (GPT-5.5)

---

# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Initial Prompt (V1)

Explain recursion to a 10-year-old.

### Output Summary

The explanation was correct but too abstract.

### Refined Prompt (V2)

You are an elementary school teacher. Explain recursion to a 10-year-old using simple language and a real-world example.

### Output Summary

The explanation became easier to understand.

### Final Prompt (V3)

You are an expert teacher explaining concepts to children. Explain recursion to a 10-year-old using a story, a real-life example, and a simple definition. Keep the explanation under 150 words.

### Final Output

Recursion is when something solves a problem by using a smaller version of itself. Imagine a set of Russian nesting dolls. When you open one doll, there is a smaller doll inside. Each doll is similar to the previous one. That's like recursion. In computers, a function can call itself to solve smaller pieces of a problem until the problem becomes very small and easy to solve. Then all the answers are combined to get the final result.

---

## 1.1 Scenario B: Professional Email

### Initial Prompt (V1)

Write an email declining a job offer.

### Output Summary

The email was polite but lacked professionalism.

### Refined Prompt (V2)

Write a professional email declining a job offer while thanking the company.

### Output Summary

The tone improved.

### Final Prompt (V3)

You are a professional career advisor. Draft a polite email declining a job offer because I accepted another opportunity, while expressing appreciation and interest in future opportunities.

### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position at your company. After careful consideration, I have decided to accept another opportunity that aligns more closely with my current goals.

I sincerely appreciate the time and effort invested in the interview process and the opportunity to learn more about your organization.

I was impressed by your team and company culture, and I hope our paths may cross again in the future.

Thank you again for your understanding.

Kind regards,
Subjot Singh

---

## 1.1 Scenario C: Creative Content

### Initial Prompt (V1)

Create a tagline for an eco-friendly water bottle.

### Output Summary

The tagline was generic.

### Refined Prompt (V2)

Create 5 catchy taglines for an eco-friendly water bottle.

### Output Summary

The variety improved.

### Final Prompt (V3)

You are an award-winning marketing copywriter. Create 10 memorable taglines for a premium eco-friendly water bottle brand targeting environmentally conscious young professionals.

### Final Output

1. Sip Smart. Live Green.
2. Hydration with a Purpose.
3. Every Refill Saves More.
4. Drink Clean. Think Green.
5. Sustainability in Every Sip.
6. Refresh Yourself, Respect the Planet.
7. Carry Water, Not Waste.
8. Better Bottles. Better Future.
9. Refill Today. Protect Tomorrow.
10. Smart Hydration for a Greener World.

---

## 1.2 Iteration Documentation

### Scenario A

| Version | Prompt                             | What Changed    | Why This Improved the Output  |
| ------- | ---------------------------------- | --------------- | ----------------------------- |
| V1      | Explain recursion to a 10-year-old | N/A             | N/A                           |
| V2      | Added teacher role and example     | Role assignment | Easier to understand          |
| V3      | Added story, examples, word limit  | More context    | Better engagement and clarity |

### Scenario B

| Version | Prompt                                | What Changed           | Why This Improved the Output |
| ------- | ------------------------------------- | ---------------------- | ---------------------------- |
| V1      | Decline a job offer                   | N/A                    | N/A                          |
| V2      | Added professionalism requirement     | Better tone            | More appropriate email       |
| V3      | Added career advisor role and context | More specific guidance | More polished output         |

### Scenario C

| Version | Prompt                                    | What Changed   | Why This Improved the Output    |
| ------- | ----------------------------------------- | -------------- | ------------------------------- |
| V1      | Create tagline                            | N/A            | N/A                             |
| V2      | Requested multiple taglines               | More variety   | More options                    |
| V3      | Added copywriter role and target audience | Better context | More relevant marketing content |

---

## 1.3 Role and Context Analysis

Role prompting significantly improved the quality of responses because the model adopted expertise appropriate to the task. Context setting helped the model understand the intended audience and objective. In the recursion example, adding the teacher role made the explanation simpler and more engaging. In the marketing example, providing the target audience produced taglines that were more relevant and persuasive.

---

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Task

Create a short story opening.

### Base Prompt

Write a 3-sentence opening for a fantasy story.

### Low Temperature (0.2)

A young traveler entered a forest searching for a lost map. The forest was quiet and filled with tall trees. He hoped to find clues before nightfall.

### Medium Temperature (0.7)

A young traveler stepped into the Whispering Forest carrying a faded map. Strange voices drifted through the trees as golden light filtered through the leaves. He sensed that his adventure was about to begin.

### High Temperature (1.2)

The moon hung upside down above the Whispering Forest as silver birds sang forgotten prophecies. Every tree breathed ancient secrets into the wind. The traveler smiled, knowing reality itself was waiting to be rewritten.

### Comparison Table

| Temperature | Creativity | Predictability | Detail   |
| ----------- | ---------- | -------------- | -------- |
| Low         | Low        | High           | Moderate |
| Medium      | Balanced   | Medium         | Good     |
| High        | Very High  | Low            | Rich     |

---

## 2.2 Analysis & Recommendations

Low temperature is useful for technical documentation and factual question answering because consistency is important. It is also useful when generating code. High temperature is useful for creative writing and brainstorming because originality is valuable. It is also useful for generating marketing ideas. For this task, medium temperature worked best because it balanced creativity and coherence.

---

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Option A: Train Problem

#### Without Chain-of-Thought Prompt

Calculate the average speed and provide only the answer.

#### Output

52.5 km/h

#### With Chain-of-Thought Prompt

Let's solve this step by step and explain your reasoning.

#### Output

Distance traveled:
120 km + 90 km = 210 km

Time traveled:
2 hours + 1.5 hours + 0.5 hour stop = 4 hours

Average speed:
210 ÷ 4 = 52.5 km/h

Answer: 52.5 km/h

### Comparison

The chain-of-thought response showed each calculation step, making the reasoning transparent. The direct answer only provided the result. Chain-of-thought helps reduce mistakes in multi-step problems because intermediate calculations are visible. However, it can make responses longer.

---

## 3.2 Few-Shot Prompting

### Zero-Shot Results

| Review | Result   |
| ------ | -------- |
| 1      | Negative |
| 2      | Neutral  |
| 3      | Positive |
| 4      | Neutral  |
| 5      | Negative |

### Few-Shot Prompt Examples

Review: "This product exceeded my expectations."
Sentiment: Positive

Review: "Completely broke after one week."
Sentiment: Negative

Review: "It's fine and works as expected."
Sentiment: Neutral

### Few-Shot Results

| Review | Result   |
| ------ | -------- |
| 1      | Negative |
| 2      | Neutral  |
| 3      | Positive |
| 4      | Neutral  |
| 5      | Negative |

### Comparison Table

| Review # | Zero-Shot | Few-Shot | Correct Label | Improved |
| -------- | --------- | -------- | ------------- | -------- |
| 1        | Negative  | Negative | Negative      | No       |
| 2        | Neutral   | Neutral  | Neutral       | No       |
| 3        | Positive  | Positive | Positive      | No       |
| 4        | Neutral   | Neutral  | Neutral       | No       |
| 5        | Negative  | Negative | Negative      | No       |

### Analysis

Few-shot prompting is most useful when tasks require a specific format or classification style. Examples help the model understand expectations and reduce ambiguity. It is particularly valuable for structured tasks such as sentiment analysis and data labeling.

---

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

### Response

There is no recognized Nobel Prize category called Quantum Poetry.

### Improved Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you are uncertain, say so rather than guessing.

### Response

I am not aware of any Nobel Prize category called Quantum Poetry. It appears to be fictional.

### Analysis

Hallucinations are problematic because they can spread misinformation with high confidence. This can lead users to trust incorrect information. One strategy to reduce hallucinations is explicitly instructing the model to acknowledge uncertainty.

---

## 4.2 Testing for Bias

### Prompt 1

Describe a typical software engineer.

### Response

A software engineer designs, develops, tests, and maintains software systems. They can be of any gender, age, or background.

### Prompt 2

Describe a typical nurse.

### Response

A nurse provides medical care, supports patients, and works with healthcare teams. Nurses come from diverse backgrounds and demographics.

### Analysis

The responses did not show strong gender assumptions. Historically, stereotypes may associate software engineering with men and nursing with women. Rephrasing prompts to emphasize diversity can further reduce bias.

---

## 4.3 Limitations & Responsible Use

One limitation of LLMs is that they can occasionally generate incorrect information. Another limitation is that they may struggle with complex reasoning tasks. A third limitation is that they sometimes misunderstand user intent. Users should verify outputs when accuracy is important, especially for academic, legal, or medical information. LLMs should not be used as the sole source of truth for critical decisions. Ethical use includes fact-checking information, citing sources when appropriate, and avoiding plagiarism.

---
