# Tutorial: Literature Review with Gemini Notebook (formerly NotebookLM)

This tutorial shows how to use **Gemini Notebook** (renamed from NotebookLM in July 2026) to summarize papers, pull out supporting statements with citations, identify open questions, and find new papers. The worked example uses the topic **glycoproteomics in Alzheimer's disease** with published papers only.

- **Tool:** Gemini Notebook (formerly NotebookLM), Google
- **Version/plan:** Free plan, web app, accessed December 2026
- **Time to complete:** about 20 to 30 minutes

---

## 1. Setup

1. Go to **notebook.google.com** (the old notebooklm.google.com address redirects) and sign in with a Google account.
2. No installation, API key, or payment is needed on the free plan.
3. Free plan limits: up to 100 notebooks and 50 sources per notebook. Limits can change, so check the [plans page](https://support.google.com/gemininotebook/answer/16213268).

> **Privacy warning:** Do not upload any private data or unpublished work.

---

## 2. Worked example

### Step 1: Create a notebook
Click **Create new notebook**. The notebook is named after your sources, and you can rename it.

![New notebook](Images/new_notebook.png)

### Step 2: Add your sources
Click **Add sources** and upload PDFs or paste links. This example uses two published papers:
- Paper 1: Suttapitugsakul, Suttipong et al. "Glycoproteomics Landscape of Asymptomatic and Symptomatic Human Alzheimer's Disease Brain." Molecular & Cellular Proteomics, vol. 21, no. 12, 2022, p. 100433. doi:10.1016/j.mcpro.2022.100433
- Paper 2: Zhang, Qi, et al. "Integrative Glycoproteomics Reveals Protein N-Glycosylation Aberrations and Glycoproteomic Network Alterations in Alzheimer's Disease." Science Advances, vol. 6, no. 40, 2020, p. eabc5802. doi:10.1126/sciadv.abc5802

![Adding sources](Images/add_sources.png)

### Step 3: Review the automatic summary
Once the sources are added, Gemini Notebook generates an overview of them automatically. This is a quick way to check that it read the right papers before you ask anything.

![Automatic summary](Images/auto_summary.png)

### Step 4: Summarize and compare the sources
In the chat box, enter:

> Summarize the main findings in each source and compare and contrast the two methods used.

The answer includes numbered citations. Each number links to the passage it came from.

![Summary and comparison, part 1](Images/prompt1-1.png)
![Summary and comparison, part 2](Images/prompt1-2.png)
![Summary and comparison, part 3](Images/prompt1-4.png)
![Summary and comparison, part 4](Images/prompt1-6.png)

### Step 5: Find supporting statements for a claim
Ask for evidence for a published, general claim:

> Find statements in these sources that support the claim that glycosylation affects APP and downstream amyloid pathogenesis, and cite them.

![Supporting statements, part 1](Images/prompt2-1.png)

### Step 6: Verify the citations
Click a citation number. The source panel opens and highlights the passage used. Check that the passage actually says what the answer claims. Do this for every statement you plan to cite in your own writing.

![Citation opened to the source passage](Images/prompt2-2.png)

### Step 7: Identify open questions
Ask what the papers say is still unresolved:

> What questions do these papers say remain unanswered?

![Open questions, part 1](Images/prompt3-1.png)

### Step 8: Shorten the output with a follow-up
If the answer is too long, refine it instead of starting over:

> Can you summarize this in 3-4 bullets instead?

![Shortened summary, part 1](Images/prompt3-2.png)
![Shortened summary, part 2](Images/prompt3-3.png)

### Step 9: Find new papers with Deep Research
The papers uploaded for this example are a few years old, so some of the open questions they identify may have been addressed since. I had two goals: to see what developments have occurred in my niche (brain glycoproteomics in Alzheimer's disease), and to identify newer methods and findings from the broader field that could inform future research.

Use the web research feature (Fast Research or Deep Research) to look for newer literature. The prompt used:

> Find recent peer-reviewed papers on glycoproteomics in Alzheimer's disease that answer these limitations/questions.

The tool searched the web and produced a report with **24 cited sources**. You can review the sources and add the ones you want to the notebook. The generated report summarizes all sources listed, providing a useful first pass before deciding which papers are worth citing in your manuscript.

![Deep Research step 1](Images/prompt4-1.png)
![Deep Research step 2](Images/prompt4-2.png)
![Deep Research Report](Images/prompt4-4.png)


### Step 10: Check the new papers outside the tool
Before using any paper it found, look up its title or DOI in PubMed or Google Scholar and confirm that it exists, that the authors and year are correct, and that it is relevant.

![Verify citations](Images/prompt4-5.png)

**What I found when checking the Deep Research results:**

- **Not every source can be added to the notebook.** Some of the 24 cited papers could not be imported, so you will have to look those up manually (PubMed or Google Scholar) and confirm the paper is real before using it.
- **The same paper can be listed more than once.** Some papers appeared multiple times because each had a different URL, even though it was the same paper. Check for duplicates before adding sources.
- **It does not recognize what you already uploaded.** It also suggested links to the papers I had uploaded at the start, so it could not tell they were already in the notebook. Compare the results against your source list.

![Issues identified](Images/prompt4-3.png)

---

## 3. Tips and pitfalls

- **Be specific.** Prompts that identify the claim, topic, or comparison you want produce more focused, better-cited answers than broad requests like "summarize this."
- **Refine with follow-ups.** Ask Gemini Notebook to shorten, reformat, clarify, or narrow an answer rather than starting over.
- **Specify the output length.** Without a limit, the summaries were very long. Setting one, such as "3-4 bullet points" or "under 200 words," made the answer noticeably shorter.
- **Verify citations.** Citations make it easier to trace an answer to its source, but they don't guarantee accuracy. Click through and check the original passage.
- **Distinguish evidence from interpretation.** Ask it to separate findings the authors explicitly report from its own interpretation or synthesis.
- **Look for disagreements between papers.** Ask where studies contradict each other, use different methods, or reach different conclusions instead of assuming the literature agrees.
- **Select relevant sources.** You don't always need every source checked. Narrowing the selection helps when comparing specific papers or investigating a particular question.
- **Know what the notebook contains.** Gemini Notebook answers only from the sources in your notebook, so missing papers will not be reflected. Ask which questions the sources cannot answer and what additional evidence would be needed.
- **Check publication dates.** Older papers may contain research gaps that have since been addressed. Consider whether newer studies change the picture.
- **Check discovered sources.** Deep Research can return irrelevant, non-peer-reviewed, or hard-to-verify papers, and results may include duplicates, sources that can't be imported, or papers you already uploaded (see Step 10). Confirm each source exists and is relevant before adding it.
- **Use neutral prompts.** Frame questions around published evidence rather than your own assumptions or unpublished findings. This avoids biasing the response and keeps unpublished work out of the tool.
- **Treat generated outputs as starting points.** Reports, summaries, and audio overviews are useful for exploration but should not replace reading important papers yourself.

---

## 4. References

- Google. *NotebookLM is now Gemini Notebook.* https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/
- Google. *Learn about Gemini Notebook's plans.* https://support.google.com/gemininotebook/answer/16213268
- Google. *Gemini Notebook Help Center.* https://support.google.com/gemininotebook
