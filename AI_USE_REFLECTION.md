## AI-Use Reflection
## Josh Buck
## DSCI 498 Final Project: Can Short Explanations Reveal a Planted Shortcut in Aqueous Solubility Prediction?

## Tools I used
I used three AI tools during this project. ChatGPT, including its Codex workspace, helped during planning and early development. I used it for brainstorming and bounced my ideas off of it. Claude reviewed my notebooks and results, helped write later analysis and exploratory code, and helped revise my report. GitHub Copilot gave inline code suggestions in VS Code.

## Planning and design
The research question and overall direction came from me. I chose aqueous solubility, the pharmaceutical scientist as the stakeholder, simplicity as the explanation principle, and the idea of planting a nonchemical shortcut so that the model’s true dependence would be known. I wrote a rough outline and went back and forth with ChatGPT to turn it into a plan. ChatGPT also ran a preliminary version of the experiment before even my proposal. After that, I decided to build a similar pipeline on my own notebooks and run every step myself, so that I understood each part instead of relying on results I had not produced.

## Code
This is where I used AI by far the most. Much of the notebook code was written using AI tools. I used these tools to write boilerplate code, while I rewrote some code and filled in gaps. Codex supplied much of the code in notebooks 01 to 08: data loading, the train-test split, the planted marker, the SHAP, LIME and permutation importance audits, the validation checks, and the figures. Claude helped write the code cells in notebooks 09 and 10, which checked attribution magnitudes and repeated the audit on all held-out compounds. Copilot suggested lines as I typed. I ran every cell myself, edited code where I disagreed with how something was done, and challenged the AI tools on their decisions when I thought it made sense to do so.

## Report and documentation
This is where AI was used the least. The ideas, structure and conclusions in the report are mine. I wrote a rough draft on my own. ChatGPT and Claude also reviewed my drafts, which led to some corrections. However, many of the suggestions they gave did not make sense to me. It was useful for corrections regarding grammar, sentence structure, and overclaiming, not the actual ideas or meaning of the report. The same is true for the decision log. ChatGPT drafted some early notebook plans and some notebook Markdown files for documentation, as well as some documentation for the repository. I checked all of this against my own understanding before committing it.

## Where AI was wrong and how I handled it
AI made several mistakes that mattered. ChatGPT’s first SHAP setup, the exact tree algorithm, failed a reconstruction check on one compound, and its first fix, converting the inputs to lower precision, did not solve it. Later testing traced the problem to rounded split thresholds. I switched to a sampled estimator and kept the failure in the report. ChatGPT also overstated what some early checks showed. For example, it described a narrower LIME kernel as narrowing the neighborhood, when it only changed how the same samples were weighted.

Claude caught that my preserved and reversed permutation importance results were mirror images by construction. Claude in turn overstated the chemical ground truth, treating the General Solubility Equation as if it told me what the model should rank first. It also described the one-feature omission rate as “more than half” when that was only held in the 200-compound audit. Both tools suggested extensions, such as varying the strength of the shortcut and adding a fourth importance method, that I chose not to do because they would expand the project without answering my question.

## How I checked AI output
I read AI output carefully and asked why it made each choice and what the alternatives were. I heavily scrutinized the decisions, suggested alternatives, and asked why it did not do something in another way instead. I consistently made the AI tools give a justification for doing something the way it was done, and questioned it. I edited boilerplate code, ran the notebooks myself, compared my results to the AI’s, and sometimes even used one AI tool to review the work of another.

LIME matched the direction of the random forest’s marker effect for 180 out of 200 compounds, which looked good at first. Then I checked the individual predictions and saw that LIME estimated a positive effect for every compound. A rule that always predicted a positive effect would have scored the same 90%. That check changed how I interpreted the result. LIME often highlighted the marker, but the sign agreement gave me little reason to trust its estimate of the effect for any individual compound.

## What I learned
AI has made coding much faster. However, it was only useful because of my careful review, guidance, and strict rules. Several of its mistakes would have affected the project negatively had I not done so. It is also important to note that my own input and prompting was extremely important in getting the tools to actually do what I wanted them to do. This is a skill that I have developed over the past couple of years, both at work and in school. These tools are a lot more powerful if you already have a working knowledge and vision of what you want to accomplish, and not so much if you do not.
