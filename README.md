<p>
<a href="https://himesh.orangerock-lab.shop/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.jpg">
    <img src="assets/hero.webp" width="100%" alt="Himesh Raj, Applied AI Engineer. Fine copper and green threads ripple behind the name.">
  </picture>
</a>
</p>

**I make everyday work easier to get right, from a batch leaving the shop floor to a speech model finishing a sentence.**

AI/ML intern at Aelyx in Indore, India. Final-year computer science student at IPS Academy, graduating June 2027.

[Portfolio](https://himesh.orangerock-lab.shop/) &nbsp;·&nbsp; [Résumé](https://himesh.orangerock-lab.shop/resume-himesh-raj.pdf) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/1himeshraj) &nbsp;·&nbsp; [mailforhimesh@gmail.com](mailto:mailforhimesh@gmail.com)

| 3 | 13 | 135 hours | 64 → 14 ms |
|:--|:--|:--|:--|
| client systems in daily use, each by 10–15 staff | AI agents in one ERP, all with read-only tools | of speech collected for a low-resource language | median order-pricing response, in a local test |

<br>

**How to read this page:** the threads take a different shape for each project, and each shape shows how that project works.

<br>

<p>
<a href="https://himesh.orangerock-lab.shop/projects/manufacturing-erp">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/erp.jpg">
    <img src="assets/erp.webp" width="100%" alt="Manufacturing ERP. One drop sends out clean rings.">
  </picture>
</a>
</p>

*One drop, one set of rings: a batch enters stock once, even if the request is retried.*

I led two developers on a paint manufacturer's ERP that follows every batch from raw material to dispatch.

<details>
<summary><b>How it works</b></summary>
<br>

- **Stock that counts once.** The final quality check and the stock update are a single transaction, so a retry can't add the same batch twice.
- **Orders without retyping.** Photographed slips and WhatsApp messages become draft orders. Uncertain product matches are left for staff to choose.
- **AI with a human in control.** 12 department specialists and a supervisor answer from live ERP data and cite their evidence. The WhatsApp assistant proposes an action, then waits for the employee to confirm it under their own permissions.

</details>

`Python` `FastAPI` `React` `PostgreSQL` `Redis` &nbsp; [Read the case study](https://himesh.orangerock-lab.shop/projects/manufacturing-erp)

<br>

<p>
<a href="https://himesh.orangerock-lab.shop/projects/loan-verification">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/loan.jpg">
    <img src="assets/loan.webp" width="100%" alt="Loan verification. Threads are turbulent on one side of a straight wire and still on the other.">
  </picture>
</a>
</p>

*Turbulent on one side of the wire, still on the other: unreviewed figures never cross into underwriting.*

I kept applicant figures out of underwriting until a reviewer approved them.

<details>
<summary><b>How it works</b></summary>
<br>

- **The review boundary.** Applicant-provided values count only after a reviewer accepts them. The backend calculation enforces this, with regression tests and CI checks behind it.
- **Document processing.** Gemini and Celery workers extract financial data and flag policy risks. Missing documents show up as missing.
- **Operations.** It runs on Docker Compose and GitHub Actions, with Prometheus and Grafana tracking model tokens, latency and cost.

</details>

`FastAPI` `Next.js` `Gemini` `Celery` `PostgreSQL` `Docker` &nbsp; [Read the case study](https://himesh.orangerock-lab.shop/projects/loan-verification)

<br>

<p>
<a href="https://himesh.orangerock-lab.shop/projects/real-time-speech">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/speech.jpg">
    <img src="assets/speech.webp" width="100%" alt="Real-time speech. A pulse and its echo close in until they are one.">
  </picture>
</a>
</p>

*A pulse and its echo become one: audio the model processes twice is billed once.*

I built the recording platform for Lisan ud-Dawat, a low-resource language, then worked on the models and live transcription that followed.

<details>
<summary><b>How it works</b></summary>
<br>

- **The data.** 50 speakers contributed 18,325 clips, 135 hours in total.
- **The language.** I trained a tokenizer and added dictionary words to it, raising whole-word coverage of 8,704 entries from 17% to 99.9%.
- **The model.** I helped deploy a fine-tuned Whisper Large V3 on an NVIDIA A40. It returns text for short audio windows in about one second.
- **The billing.** Usage counts finalized speech only, leaving out repeated partials and silence.
- **The voice agent.** Pipecat, Whisper and ChromaDB retrieval, with a three-tier Gemini gateway that keeps a conversation going when a model fails.

</details>

`Node.js` `WebSockets` `Whisper` `RunPod` `PostgreSQL` `Redis` &nbsp; [Read the case study](https://himesh.orangerock-lab.shop/projects/real-time-speech)

<br>

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/sentinel.jpg">
  <img src="assets/sentinel.webp" width="100%" alt="Sentinel. A restless surface goes still as it is pinned at evenly spaced points.">
</picture>
</p>

*A restless surface, pinned until it holds: every claim is fastened to a quote or thrown out.*

I built a research-paper checker that rejects any extracted claim it can't match to a quote from the page. It was a college team project: I wrote most of the code, and my teammates wrote the documentation.

<details>
<summary><b>How it works</b></summary>
<br>

- **No quote, no claim.** Gemini transcribes each page. Code then checks that the supporting quote is in the transcript and that each number is in the quote.
- **Checking the arithmetic.** It recomputes p-values and uses the GRIM test to find averages that are impossible for the stated sample size.
- **Advice, then a person.** Results point a reviewer to what deserves a closer look. The reviewer decides what they mean. More than 380 automated tests cover the system.

</details>

`Python` `FastAPI` `Vertex AI` `PostgreSQL` `Next.js`

<br>

<p>
<a href="https://welcomeatithi.com">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/atithi.jpg">
    <img src="assets/atithi.webp" width="100%" alt="Atithi. Separate ripples, each contained between straight wires.">
  </picture>
</a>
</p>

*Ripples that stop at the wall: many hotels share one system, and each sees only its own data.*

I built hotel software that runs bookings, check-in and GST invoices in one place. Freelance, from product design to backend and frontend.

<details>
<summary><b>How it works</b></summary>
<br>

- **One hotel, one boundary.** PostgreSQL row-level security filters every request by hotel. The setting lasts for one transaction, so it can't carry over into the next.
- **Checkout that doesn't wait for paperwork.** A guest who has paid can leave while the GST details are still incomplete. A stay with money owed can't be checked out.
- **Support the hotel can see.** Support sessions are read-only, need a stated reason, email the hotel first and end within 30 minutes. The backend has more than 200 Go tests.

</details>

`Go` `PostgreSQL` `Next.js` `TypeScript` &nbsp; [Visit welcomeatithi.com](https://welcomeatithi.com)

<br>

### Code you can open

Client work stays private. These are public:

| Project | What it does | Built with |
|:--|:--|:--|
| [**ZeroVault**](https://github.com/HimeshRaj77/ZeroVault_mono) | Answers salary questions without exposing anyone's record, using differential privacy, a privacy budget for each user and an audit log. Won 1st prize in Phase 1 and 3rd in Phase 2 of UDAAN, among 500+ participants. | Java, Spring Boot, React |
| [**Lisan ud-Dawat voice agent**](https://github.com/HimeshRaj77/middle-llm) | Holds a live spoken conversation, and switches to the next Gemini tier when one fails. | Python, Pipecat, ChromaDB |
| [**Text-to-speech training**](https://github.com/HimeshRaj77/TTS-training-pipeline) | Fine-tunes four speech models on A100 machines that can be shut down at any moment, and resumes where it stopped. | Python, Bash, Google Cloud |

I also built **CodeReviewer**, a desktop tool that reads Java syntax trees to find complex or deeply nested code, then asks a language model running on the same machine for fixes, so the code never leaves it.

### What I work with

| Area | Tools |
|:--|:--|
| **Languages** | Python, TypeScript, JavaScript, Go, Java, SQL |
| **Applications** | FastAPI, React, Next.js, Node.js, Spring Boot, PostgreSQL, Redis, Celery, WebSockets |
| **AI and speech** | LLM agents, retrieval, Gemini, Vertex AI, Whisper, Pipecat, LoRA fine-tuning, Qdrant, ChromaDB, OCR |
| **Platform** | Docker, GitHub Actions, Nginx, Prometheus, Grafana |

### Away from the keyboard

I host live events, including TEDx "Constellation" and Swaranjali 2k26, and bring classical Hindi poetry on stage with me, especially Ramdhari Singh Dinkar. I'm also learning Japanese.

<br>

<p>
<a href="mailto:mailforhimesh@gmail.com">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/rest.jpg">
    <img src="assets/rest.webp" width="100%" alt="Have a system to untangle? The threads are at rest, with one lit.">
  </picture>
</a>
</p>

*At rest, one thread lit: waiting for the next thing to ring it.*

I'm open to engineering roles and collaboration. Write to [mailforhimesh@gmail.com](mailto:mailforhimesh@gmail.com).
