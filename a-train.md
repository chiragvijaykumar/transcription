---
layout: default
title: aTrain (Win & Mac)
nav_order: 5
parent: Workshop Activities
---

# aTrain Transcription

![aTrain transcription interface](media/atrain-gif01-openfile.gif)

aTrain is a free, open-source transcription tool that runs entirely on your laptop using the Whisper AI model. Because it never connects to the internet, your audio data stays completely on your machine — making it the right choice for sensitive research data that isn't covered by cloud-based ethics approval.

Unlike Microsoft 365 which uses a single fixed model, aTrain lets you choose between multiple models that trade off speed against accuracy. This activity will help you understand that trade-off and choose the right model for your hardware and research needs.

> **Citation requirement:** If you use aTrain in your research, you must cite the aTrain research paper:
> Schneider, J., et al. (2024). aTrain — a tool for privacy-preserving automatic transcription of audio files. *Journal of Behavioral and Experimental Finance*. [https://doi.org/10.1016/j.jbef.2024.100891](https://doi.org/10.1016/j.jbef.2024.100891)

If you get stuck at any point, ask the instructor.

---

## Learning goals

By the end of this activity, you will be able to:

* Install aTrain and download at least one transcription model.
* Transcribe an audio file with speaker detection enabled.
* Choose the appropriate model based on your computer's speed and your accuracy requirements.
* Evaluate transcript accuracy and compare it to the Microsoft 365 output from the previous activity.
* Explain when aTrain is the ethically required choice over cloud-based tools.

---

## 1) Install aTrain

**Windows:**
* Download from the [Microsoft Store](https://apps.microsoft.com/detail/9N15Q44SZNS2?hl=en-us&gl=US) — no admin permission required.
* If the Microsoft Store is disabled on your machine, use the [direct download](https://business-analytics.uni-graz.at/en/research/atrain/download/) instead.

**Mac:**
* Download from the [aTrain direct download page](https://business-analytics.uni-graz.at/en/research/atrain/download/).
* aTrain on Mac requires an **Apple Silicon processor** (M1, M2, M3, or M4). If you have an Intel Mac, skip to the self-check and reflection sections — you will not be able to run aTrain on your machine.

Open aTrain after installing to confirm it launches correctly before moving on.

---

## 2) Download a transcription model

aTrain offers several models based on the open-source Whisper AI. Larger models are more accurate but slower — choose based on your computer's speed and how much time you have.

| Model | Size | Speed | Accuracy | Best for |
|---|---|---|---|---|
| **Tiny** | ~75MB | Very fast | Lower | Quick drafts, fast computers |
| **Base** | ~145MB | Fast | Moderate | General use |
| **Small** | ~465MB | Moderate | Good | Most research transcription |
| **Medium** | ~1.5GB | Slow | Very good | High-accuracy needs |
| **Large** | ~3GB | Very slow | Best | Maximum accuracy, newer hardware |

**For this workshop, start with the Tiny model** so the transcription completes within the session time. You can download larger models afterward to compare.

1. In aTrain, click **Models** in the left panel.
2. Find the **Tiny** model and click **Download**.
3. Wait for the download to finish, then click **Transcribe** in the left panel to return to the main screen.

   ![Choose model in aTrain](media/atrain-gif02-choosemodel.gif)

> If you have a newer, faster laptop and want to try a better model, download **Small** instead — it gives noticeably better accuracy without the very long wait of Medium or Large.

---

## 3) Transcribe your audio file

Use the same audio file you used in the Microsoft 365 activity so you can compare results directly.

If you don't have it downloaded yet, grab one of these:
* [6-minute interview — for older or slower computers](media/makerspaces-6m.mp3)
* [30-minute interview — for newer computers](media/makerspaces-30m.mp3)

1. In aTrain, click **Select File** under the **Transcribe** tab and choose your audio file.

   ![Select file in aTrain](media/atrain-gif01-openfile.gif)

2. Under **Select model**, choose the model you downloaded (e.g., Tiny).

3. Under **Select language**, choose **English** (or the language of your audio file).

4. Turn on **Speaker detection** and enter the number of speakers in your file. For the sample interview, enter **2**.

5. Click **Start** to begin transcription.

   ![Configure and start transcription](media/atrain-gif03-otherchoices.gif)

6. Wait for the transcription to complete. With the Tiny model on a typical laptop, the 6-minute file takes roughly 1–3 minutes. The 30-minute file will take longer.

---

## 4) Find and open your transcript

When transcription finishes, aTrain automatically opens the folder where the output was saved.

* The file named **transcription.txt** contains the full transcript.
* Open it in any text editor (Notepad, TextEdit, VS Code) or copy the contents into Word.

If you need to find a past transcription:
1. Click the **Archive** button in the left panel.
2. Find your transcription in the list and click **Open**.

   ![Access saved transcription in aTrain](media/atrain-gif04-savedfile.gif)

---

## 5) Evaluate transcript accuracy

Run the same accuracy spot-check you did for Microsoft 365 so you can make a direct comparison.

**Step 1 — Spot-check three moments**

Pick three timestamps and compare the transcript to the audio:

| Timestamp | What the audio says | What aTrain says | Accurate? | Error type |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

**Step 2 — Compare to Microsoft 365**

Fill in this comparison table using your results from both activities:

| Criterion | Microsoft 365 | aTrain (Tiny model) |
|---|---|---|
| Approximate error rate | | |
| Speaker detection accuracy | | |
| Time to transcribe | | |
| Transcript format out of the box | | |
| Would you use this for sensitive data? | | |
| Ethics disclosure required? | | |

> **Reflection:** Based on your comparison, which tool produced the more accurate transcript? Which would you choose for your own research, and why? Is accuracy the only factor, or does the ethics situation change your answer?

---

## 6) Try a different model (optional)

If time permits, download a second model — **Base** or **Small** — and transcribe the same file again.

1. Click **Models** in the left panel and download **Base** or **Small**.
2. Return to **Transcribe**, reselect your file, choose the new model, and run it.
3. Compare the output to your Tiny model transcript:
   * How many errors did the larger model fix?
   * How much longer did it take?
   * Is the accuracy improvement worth the extra time for your use case?

> **Key insight:** For most research transcription, the **Small** model offers the best balance of speed and accuracy on modern hardware. The Tiny model is a useful starting point for testing, but probably not what you'd use for final research transcripts.

---

## 7) Post-transcription workflow

A transcript from any tool — cloud or local — is a first draft, not a finished product. Before using it in research, you need to clean it.

**Minimum cleaning steps for any research transcript:**

1. **Listen and correct** — play back the audio while reading the transcript; fix every error you catch.
2. **Fix speaker labels** — aTrain labels speakers as "Speaker 1", "Speaker 2" etc. Replace these with meaningful labels (e.g., "Interviewer", "Participant") or anonymized codes (e.g., "P01").
3. **Handle inaudible sections** — mark anything you genuinely can't hear as `[inaudible]` rather than guessing.
4. **Note non-verbal cues** — if relevant to your analysis, add notes like `[laughs]`, `[long pause]`, `[speaks quietly]`.
5. **Redact identifying information** — if participants mentioned names of other people, locations, or other identifiers they didn't intend to disclose, replace with `[name redacted]` or similar.
6. **Save a clean copy** — keep the original raw transcript and save your cleaned version as a separate file.

> **For qualitative coding:** Once cleaned, your transcript is ready to import into qualitative software like NVivo or Atlas.ti, or to load into NotebookLM for AI-assisted thematic analysis (see the [Advanced GenAI Research Tools workshop](https://uviclibraries.github.io/genai-research-tools-adv/5-qual-coding.html)).

---

## Self-check (2 min)

* Did aTrain correctly identify **both speakers** in your audio file?
* Did you complete the **accuracy comparison table** between aTrain and Microsoft 365?
* Do you know how to find a past transcription using the **Archive** feature?
* Can you explain in one sentence why aTrain is the right choice for data not covered by your cloud ethics approval?
* Do you know the **next steps** to clean your transcript before using it in research?

---

## Badge evidence

Save a screenshot of:
1. Your completed **accuracy comparison table** showing results from both Microsoft 365 and aTrain side by side.
2. Your answer to the reflection question in Section 5 — which tool would you use for your own research and why — written in your own words.

---

[NEXT STEP: Earn a Workshop Badge](informal-credentials.html)
