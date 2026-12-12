# Prompt progression

The same task run five ways, each building on the last. Comparing the outputs shows how much each layer of context and structure changes the result.

## Prompt 1

```text
I am assisting a commercial insurance advisor preparing for a client renewal. Prepare an outline for a renewal briefing to guide their meeting with the client. Follow best practices used in industry for these briefings.
```

## Prompt 2

```text
You are assisting a commercial insurance advisor preparing for a client renewal.

Your objective is to prepare a concise renewal briefing for Lakeview Precision Manufacturing.

Tasks:

1. Summarize the client’s operations and exposures.
2. Identify the most important loss trends from the loss run.
3. Identify information that appears to be missing.
4. Recommend the top 5 follow-up questions the advisor should ask.

Constraints:

- Use only the information in the uploaded files.
- Do not invent policy details or claim facts.
- Do not make final coverage recommendations.
- If information is missing, say so clearly.

Output Format:

1. Executive summary
2. Key exposures
3. Loss trends
4. Missing information
5. Top 5 follow-up questions
```

## Prompt 3

```text
Improve this briefing by also considering these files from Google Drive and the attached e-mails. Then, afterwards, briefly summarize what additional insights (from these new documents) were used to improve the briefing. (Things that were not known previously.)
```

## Prompt 4

```text
/commercial-renewal-prep Update the briefing based on the guidelines in this skill. Then, afterwards, briefly summarize what you changed in the briefing based on those guidelines.
```

## Prompt 5

```text
/commercial-renewal-prep Improve this “renewal readiness” briefing by also considering the files in this folder. Then, briefly summarize what additional insights (from these documents) were used to improve the briefing. (Things that were not known previously.)  … Additionally, create two versions of the briefing.  One that is more concise and another that is more detailed.  Save them in a new sub-folder called “Renewal Readiness Documents”
```
