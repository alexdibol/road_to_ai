# The Road to Artificial Intelligence
### From BERT to autonomous agents

**Alejandro Reynoso · December 2026**

[**Enter the learning platform →**](https://alexdibol.github.io/road_to_ai/)

## Purpose

This collection presents the evolution of modern artificial intelligence from the perspective of financial practitioners. Rather than simply cataloguing models, it examines how training objectives, reasoning capabilities and the ability to delegate tasks have changed.

Five questions organise the journey: fill in a blank, continue a text, satisfy a judge's preferences, reach a correct answer, and complete a task. Through these objectives, the collection explores the origins of the transformer, BERT, GPT-2, fine-tuning, preference learning, DeepSeek-R1, Claude Haiku 5.5 and autonomous agents.

## Learning materials

| Level | Resource | Focus |
|---|---|---|
| 01 | [The cartoon handbook](https://alexdibol.github.io/road_to_ai/#historietas) | An illustrated conversation with artificial intelligence. |
| 02 | [The visual handbook](https://alexdibol.github.io/road_to_ai/#manual) | Ten infographics, questions and experiments. |
| 03 | [The monograph](https://alexdibol.github.io/road_to_ai/#monografia) | From BERT to autonomous agents. |
| 04 | [The audio lecture](https://alexdibol.github.io/road_to_ai/#conferencia) | A complete English lecture. |
| 05 | [The computational laboratory](https://alexdibol.github.io/road_to_ai/#laboratorio) | Five stages of experimentation. |
| 06 | [Further study](https://alexdibol.github.io/road_to_ai/#further-study) | From text to judgment: how training evolves. |

The cartoon handbook introduces fictional characters and distinguishes facts from narrative licence. The visual handbook organises ten infographics with questions for teams and connections to experiments. The monograph develops the foundations, evidence and implications for finance.

## Computational laboratory

| Notebook | Content |
|---|---|
| NB1 | BERT: attention, transformer architecture and experiments with a small model. |
| NB2 | GPT-2: full fine-tuning versus LoRA, with credit-rating examples. |
| NB3 | Training a reasoning model: supervised cold start, GRPO, rewards and distillation. |
| NB4 | Claude Haiku 5.5: reasoning effort, calibration, preferences and cost. |
| NB5 | Autonomous agents: tools, loops, planning, MCP, controls and reliability. |

The notebooks combine questions addressed to models with experiments and measurements. Some exercises use external services and require personal credentials. Never disclose API keys or confidential information.

## Further study

### 1.1. [From Text to Judgment](https://alexdibol.github.io/road_to_ai/further-study/from-text-to-judgment.html)

Trace the evolution of training from text prediction to instruction, reasoning practice and action.

- [Handbook: From Text to Judgment — visual guide (PDF)](https://drive.google.com/file/d/1r92ykGGfBhMR4ZGIZSOpXc27YVSd8_uw/view)
- [Monograph: From Text to Judgment (PDF)](https://drive.google.com/file/d/1CqA5uIJS912Z2oEqcheqL_1s2aK1bvcR/view)
- [Audio lecture: From Text to Judgment (MP3)](https://drive.google.com/file/d/1zvnNOkBwo1P4au2_GVvyftp5wy24wL2m/view)
- [Computational laboratory: Four Kinds of Training (IPYNB)](https://drive.google.com/file/d/1h0Cc01JgvlqiHDtkn1lvRjf0-sGfdP8D/view)

## Generative AI disclosure, authorship and accountability

**Disclosure of AI-assisted production.** Generative artificial intelligence tools were used in preparing and producing some educational materials, including, where applicable, written explanations, illustrations, translations, audio presentations, computational examples and code.

**Human authorship and intellectual agency.** Alejandro Reynoso retains intellectual, pedagogical and editorial direction of the project. Its conception, formulation of questions, selection and organisation of content, supervision of AI-assisted work and decisions concerning the final presentation remain the responsibility of the human author. Generative AI is a tool and collaborative aid, not an author or independently accountable contributor.

**Responsibility.** The author assumes responsibility for the content, interpretations, editorial decisions and integrity of the materials. AI assistance does not transfer or diminish human accountability. Materials may contain errors, omissions or inaccuracies; readers should independently verify claims, references and computational results.

**Educational-use disclaimer.** Materials are provided for educational and research purposes only, on an as-is basis, without warranties of accuracy, completeness, reliability or fitness for a particular purpose. They do not constitute financial, investment, legal or regulatory advice. Examples and simulations are neither validated production systems nor reconstructions of proprietary models. Users should observe institutional policies, confidentiality requirements and third-party terms.

**Independence and third-party rights.** References to models and providers are descriptive and educational. They do not imply affiliation, sponsorship or endorsement. Third-party names, trademarks and intellectual property remain the property of their respective owners.

## Repository and access

This repository hosts the English-language educational landing page. Original learning materials remain in Google Drive and are subject to its sharing permissions. The complete English audio lecture is available through the landing page.

```text
road_to_ai/
├── README.md
└── docs/
    ├── index.html
    ├── logo.webp
    ├── further-study/
    │   └── from-text-to-judgment.html
    └── .nojekyll
```

The static website is designed for GitHub Pages publication from the `main` branch and the `/docs` directory. No build step is required.

Copyright © 2026 Alejandro Reynoso.
