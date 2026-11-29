<img src="./assets/alpine-first-light.svg" width="100%" alt="Aryan Arora. Intelligence, engineered. First light on a snow-covered summit." />

# <a name="applied-ai--software-engineering"></a><img src="./assets/heading-applied-ai.svg" width="650" alt="Applied AI &amp; software engineering" />

I’m Aryan, a software developer pursuing **artificial intelligence and machine learning**. I build tools that make model behavior visible, from a dashboard that shows an agent learning to land to a benchmark that measures what happens when you shorten a prompt.

[LinkedIn](https://in.linkedin.com/in/aryan-arora-a9281a319) · [Repositories](https://github.com/Aryan-Arora?tab=repositories)

## <a name="selected-work"></a><img src="./assets/heading-selected-work.svg" width="240" alt="Selected work" />

### <a name="prompttoken"></a>[<img src="./assets/project-prompttoken.svg" width="192" alt="PromptToken" />](https://github.com/Aryan-Arora/prompttoken)

I built a React and FastAPI tool for inspecting prompt token usage and testing how much text can be removed before answer quality drops.

- **Compression workflow.** Compare token counts across tokenizers, protect phrases that must survive, and inspect every change in a side-by-side diff.
- **Evaluation.** I compared rule-based cuts, model-based pruning, question-aware sentence selection, and random removal. At a similar token budget, selecting sentences relevant to the question retained more F1 than model-based pruning in both models. [Benchmark methodology and results](https://github.com/Aryan-Arora/prompttoken/blob/main/context.md#benchmark-results-seed-0-n200-squad-v11-validation-examples)

<img src="./assets/prompttoken-benchmark.svg" width="100%" alt="Question-aware compression cut input tokens by 30.8% and retained 91.2–92.7% of baseline F1 across two models on 200 SQuAD v1.1 validation examples." />

### <a name="reinforcement-learning-dashboard"></a>[<img src="./assets/project-reinforcement-learning-dashboard.svg" width="447" alt="Reinforcement Learning Dashboard" />](https://github.com/Aryan-Arora/rl-agent-dashboard)

I built a 2D lander in Gymnasium and trained **PPO, DQN, and A2C** on the same environment and reward function. The dashboard makes their behavior visible while training runs.

- **What viewers see.** Rendered landing attempts, per-episode rewards, and a rolling 100-episode average help viewers connect changes in the reward curve to what the agent actually does.
- **System design.** Training writes metrics, rendered frames, and checkpoints to disk. A FastAPI service supplies the metrics and frames to a Next.js dashboard, so the training process and web service can restart independently.

### <a name="resumematch"></a>[<img src="./assets/project-resumematch.svg" width="198" alt="ResumeMatch" />](https://github.com/Aryan-Arora/resumematch)

I built a tool that turns a job description and a batch of résumés into a shortlist for recruiter review. It shows what contributed to each match so reviewers can inspect the result.

- **Matching.** The pipeline parses PDF and DOCX files, compares them with the job description using local embeddings, and reports matched and missing skills alongside the score.
- **Reliability.** Files are saved before background parsing begins, so queued work can resume after a restart. The test suite covers skill extraction, scoring, and the upload queue.

### <a name="hostiggo"></a>[<img src="./assets/project-hostiggo.svg" width="136" alt="Hostiggo" />](https://github.com/Hostiggo-Codebase/hostiggo-full-website)

I worked on search for Hostiggo’s homestay platform, where misspelled destinations and sparse inventory could leave travelers on an empty results page.

- **Search behavior.** I added place-name aliases and typo tolerance, filtered suggestions to destinations with live listings, and added a fallback that widens the search radius from 15 km up to 200 km when exact results are sparse.
- **Results experience.** Exact stays still appear first. Nearby results keep the traveler’s existing filters and show their distance from the original destination. [Merged search change](https://github.com/Hostiggo-Codebase/hostiggo-full-website/pull/210)

---

If you’re hiring for applied AI, machine learning, or software engineering, [let’s talk on LinkedIn](https://in.linkedin.com/in/aryan-arora-a9281a319).
