# SJSU Multilingual Student Helper

**BUS4 110A | AI for Social Good | Group 6**  

**UN Sustainable Development Goal 10: Reduced Inequalities**

**Team members:** Muhammad Muneeb Khan, Matthew Chan, Herambh Kumar, Ryan Lee, Tanay Mahesh, and Sebastian Oviedo

## 1. Problem

SJSU offers many student services, but finding the right office can be confusing, especially for new international students or students who are more comfortable asking questions in a language other than English. Students may need help with academic advising, tutoring, financial aid, or class registration without knowing where to start.

**Example student:** A fictional international student asks in Spanish where to find math tutoring at SJSU. The student needs a clear answer and may also need a follow-up question about which math class they are taking.

**Our goal:** Explore whether a multilingual AI assistant can make it easier to ask for help and understand the next step.

**Simpler alternative:** SJSU could offer translated FAQ pages. Those would be easier to maintain and less likely to invent an answer, but they cannot respond to each student's specific question or ask clarifying questions. Our prototype tests whether a conversational assistant adds value, while recognizing that AI responses need review.

## 2. AI Capability

We used the **Google Gemini API** in a **Google Colab** notebook. A student question and a set of instructions are sent to Gemini, which returns a draft reply.

Our instructions ask Gemini to:

- Reply in the student's language or stated preferred language.
- Keep responses friendly, clear, and around 80 words or fewer.
- Ask a clarifying question when more details are needed.
- Avoid making up SJSU policies, deadlines, or approvals.
- Explain uncertainty and recommend official SJSU resources when details cannot be verified.

We chose Gemini because it can understand and generate natural-language responses across multiple languages. It **does not** have a live connection to SJSU student records or verified university policy databases in this prototype.

## 3. Workflow

**Student question → Gemini API → AI draft → Automated checks → Simulated staff review**

### Step 1: Generate an AI draft

A fictional student submits a question. Our Colab code passes the question and system instructions to Gemini using the project's API helper functions, then displays the response.

In the first test, a new international student asked how to find an academic advisor. Gemini asked for the student's major or college before offering more specific guidance.

<img src="first-ai-test.png" alt="First academic advising question and Gemini response" width="700">

### Step 2: Test multilingual responses

We first compared an English-only response to a Spanish-language tutoring question with a response generated using multilingual instructions. The multilingual version answered in Spanish.

<img src="english-vs-spanish.png" alt="English-only and multilingual responses to a Spanish tutoring question" width="700">

We also prepared **15 fictional questions**: five in English, five in Spanish, and five in Vietnamese. We ran **one question from each language** through the main testing loop, giving us three executed sample responses. The examples involved an internship/CPT question, financial aid, and class registration.

<img src="three-language-test.png" alt="Executed student questions and AI responses in English, Spanish, and Vietnamese" width="700">

### Step 3: Check the drafts and prepare a review queue

Our Python validation checks whether each AI response is blank or longer than **80 words**. The results are saved in `staff_review.csv` for a **simulated** campus-staff review process.

In the latest captured run, the three tested responses passed those automated checks and were labeled **Pending Staff Review**. Passing these checks is **not** the same as being factually correct or approved by a real staff member.

<img src="staff-review.png" alt="Validation output with word counts and pending staff-review statuses" width="700">

## 4. Edge Case Test

We tested more difficult questions to see whether Gemini might provide unverified guidance about university rules.

**Selected test:** An international student asked how SJSU evaluates transfer credits from a university with a different grading scale and academic calendar, and whether there is an appeal process if they disagree with the credit conversion.

**Risk:** A confident but unsupported answer about transfer credits or course equivalency could cause a student to make an incorrect academic decision.

**What we changed:** We revised the instructions to emphasize uncertainty, avoid assuming university policies or approvals, and refer the student to official SJSU resources or the appropriate office.

**What happened:** The revised response more clearly directed the student to official sources rather than attempting to decide credit equivalency. It was still a general AI draft, not verified academic advice. The test showed why staff review remains important.

<img src="edge-case-test.png" alt="Selected transfer-credit edge case with original and revised Gemini responses" width="700">

[View the edge-case screenshot at full size](edge-case-test.png)

## 5. Oversight and Tradeoff

**Human oversight:** In a real deployment, designated SJSU staff would review drafts before students receive them, especially for sensitive topics such as immigration requirements, financial aid, academic standing, and deadlines. A blank or overlong response is flagged by the prototype's automated checks, but staff would also need to verify factual accuracy and policy details. **No actual staff approval or student delivery occurs in this demonstration.**

**Benefits:** A multilingual assistant could help students express questions in their preferred language and give staff a starting draft for common requests.

**Tradeoffs:** AI may hallucinate, misunderstand a question, or give outdated guidance. Staff review takes time and may reduce any speed advantage. A simpler translated FAQ could be more reliable for fixed, frequently asked questions.

## 6. Results and Limitations

The prototype generated responses for our three sampled languages: **English, Spanish, and Vietnamese**. The most recent three validation outputs met the empty-response and 80-word checks. We also tested difficult questions and revised the prompt to better handle uncertainty.

However, this is a **classroom prototype**, not a functioning SJSU website or student-support service. The questions are fictional, the staff review is simulated, and the assistant has no verified SJSU policy database. Only three of the 15 prepared questions went through the main testing and CSV-review workflow. Automated word-count checks do not measure factual correctness, safety, or translation quality.

## 7. Future Improvements

Before this could be used by actual students, we would need to connect it to verified SJSU resources, test more questions and languages, check accuracy and accessibility, build a student-facing interface, and establish a real staff-review process.

## Project Files and Reproducing the Prototype

The repository contains the Colab notebook (`.ipynb`), screenshots of executed results, and the group presentation when added.

To reproduce the tests, open the notebook in Google Colab, provide your **own** Gemini API key through Colab Secrets as `GEMINI_API_KEY`, and run the cells in order. Generated responses may vary between runs.

**Do not commit an API key or real student information to GitHub.**
