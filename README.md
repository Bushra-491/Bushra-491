<div align="center">

<img src="assets/banner.svg" alt="Bushra Saleem, Python and AI Developer, LLM applications" width="100%">

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-0d1117?style=for-the-badge&logo=linkedin&logoColor=2dd4bf&labelColor=0d1117&color=30363d)](https://www.linkedin.com/in/bushra-saleem-89ab03371/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-profile-0d1117?style=for-the-badge&logo=huggingface&logoColor=2dd4bf&labelColor=0d1117&color=30363d)](https://huggingface.co/BushraSaleem491)
[![Email](https://img.shields.io/badge/Email-say%20hi-0d1117?style=for-the-badge&logo=gmail&logoColor=2dd4bf&labelColor=0d1117&color=30363d)](mailto:bushrasaleem1020@gmail.com)

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">

**Now**<br>
Looking for remote Python, AI/ML and LLM roles. Full-time shifts in any time zone.

</td>
<td width="33%" valign="top">

**Also open to**<br>
Collaborations, volunteer work and pilot projects in LLM applications.

</td>
<td width="33%" valign="top">

**How I work**<br>
Build a baseline. Measure it on real test cases. Change one thing at a time. Say what failed.

</td>
</tr>
</table>

<br>

## Featured: Document Q&A (RAG) on audio deepfake research papers

Ask a question about three research papers. The system finds the best text pieces, sends them to an LLM, and answers with the paper and page. If the answer is not in the text, it says "I don't know".

```
clean → chunk → embed → hybrid search (meaning + keyword) → Gemini answer
PyMuPDF   65 words   MiniLM     cosine + BM25, top 10         cites paper + page
```

<img src="assets/rag-results.svg" alt="Results: meaning search 7 of 15, hybrid 10 of 15, keyword 11 of 15. Answers: 8 correct, 3 partly correct, 4 refused." width="100%">

- Tested on 15 questions **I wrote myself**, plus 3 questions the papers cannot answer. All 3 were refused.
- I reran all answers once. The wording changed and one answer flipped, so the results are not fully stable yet.
- The repo README lists every failure and every limit.

[**View the repo →**](https://github.com/Bushra-491/RAG-App)

<details>
<summary><b>More numbers: all four values of k</b></summary>

<br>

| Chunks retrieved | Meaning | Keyword | Hybrid |
|:---:|:---:|:---:|:---:|
| 1 | 3 / 15 | 4 / 15 | 6 / 15 |
| 3 | 6 / 15 | 7 / 15 | 7 / 15 |
| 5 | 7 / 15 | 8 / 15 | 9 / 15 |
| 10 | 7 / 15 | 11 / 15 | 10 / 15 |

</details>

<br>

## Other projects

<table>
<tr>
<td width="33%" valign="top">

### AutoFormFill-AI
`Python` `Selenium` `rapidfuzz`

Reads applicant data from a CSV and fills several Google Forms for several applicants in one run.

- Fuzzy matching links form questions to CSV columns
- Remembers what it learned in JSON files
- Handles text, dropdowns, radio buttons, checkboxes
- Asks you when it is not sure, then remembers
- Rule-based. No LLM.

[View repo →](https://github.com/Bushra-491/AutoFormFill-AI)

</td>
<td width="33%" valign="top">

### Lieferoo
`Remote project` `Python` `PostgreSQL`

Food delivery app for a pilot project on Koready.

- Built the user and rider screens and connected them with Python
- Stored all orders in a PostgreSQL database
- Deployed on Vercel
- No LLM

[View repo →](https://github.com/Bushra-491/Lieferoo)

<!-- TODO (Bushra): replace the two bullets above with 3-4 real bullets: what Lieferoo does, who it was for, tools used, what you built. -->

</td>
<td width="33%" valign="top">

### TrueTone
`TensorFlow` `Hugging Face` · *paused*

Deep learning system that classifies audio as Original, AI Generated or Combined. My Final Year Project.

- 1,530+ Urdu audio files collected by hand
- 10,700+ files after 7 augmentation techniques
- 34 audio features per file, neural network, TFLite model
- Worked in 2025, stopped working in 2026. I found mistakes in my own data and code, and paused it. The README has the full story.

[View repo →](https://github.com/Bushra-491/True-Tone-Urdu-Model) · [Demo](https://bushrasaleem491-truetone-urdu.hf.space/) *(older model)*

</td>
</tr>
</table>

<br>

<details>
<summary><b>Tech stack</b></summary>

<br>

| | |
|:---|:---|
| **LLM and search** | Gemini API, sentence-transformers, BM25, PyMuPDF |
| **ML and audio** | TensorFlow, TensorFlow Lite, scikit-learn, librosa, pydub |
| **Data** | pandas, NumPy |
| **Automation** | Selenium, rapidfuzz |
| **Deployment** | Hugging Face Spaces, Gradio, Git |
| **Learning now** | RAG evaluation, AI agents |

</details>

<details>
<summary><b>Education and certification</b></summary>

<br>

- BS Information Technology, University of Gujrat (2025, CGPA 3.67)
- AWS Data Analytics, Coursera (January 2025)

</details>

<br>

<div align="center">

[LinkedIn](https://www.linkedin.com/in/bushra-saleem-89ab03371/) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/BushraSaleem491) &nbsp;·&nbsp; [GitHub](https://github.com/Bushra-491) &nbsp;·&nbsp; [Email](mailto:bushrasaleem1020@gmail.com)

</div>
