# SJSU-Multilingual-Student-Helper
**BUS4 110A – AI for Social Good Project**

**Group 6:** Muhammad Muneeb Khan, Matthew Chan, Herambh Kumar, Ryan Lee, Tanay Mahesh, Sebastian Oviedo

**Sustainable Development Goal:** SDG 10 – Reduced Inequalities

## 1. Problem

San José State University has students from many different backgrounds, including international students and students who experience language barriers. Some students may struggle to understand where to find academic advising, tutoring, financial aid information, or other campus services.

For example, imagine a new international student who needs help finding an academic advisor but does not know which office to contact. Language differences and unfamiliarity with university services can make this process more difficult.

Our goal is to create a multilingual AI assistant that helps students ask questions in their preferred language and receive understandable guidance.

**Simpler Alternative:** SJSU could provide translated FAQ pages covering common student questions. However, FAQs cannot easily respond to individual situations or ask follow-up questions. Our AI prototype explores whether conversational responses could provide more personalized guidance.

## 2. AI Capability

Our prototype uses the **Google Gemini API** to generate responses to fictional student questions.

Gemini can understand questions written in different languages and generate helpful responses in those languages.

We used instructions that encourage the AI to:

- Respond in the student's preferred language.
- Keep answers friendly and concise.
- Avoid inventing university policies or information.
- Ask clarifying questions when needed.
- Acknowledge uncertainty and direct students to official resources when information cannot be verified.

We chose this capability because multilingual communication and natural-language understanding directly address our project's problem.

## 3. Workflow

### First AI Test
![First AI Test](first-ai-test.png)

### Multilingual Testing
![English vs Spanish](english-vs-spanish.png)

![Three Language Test](three-language-test.png)

### Automated Validation and Staff Review
![Staff Review](staff-review.png)

Our prototype follows this process:

**Student Question → Gemini API → AI Draft → Automated Validation → Simulated Staff Review**

**Step 1: Student Question**

A fictional student submits a question about an SJSU service, such as academic advising, financial aid, or course registration.

**Step 2: Gemini Generates a Response**

The question and system instructions are sent to Gemini through an API request. Gemini returns a draft response.

**Step 3: Multilingual Testing**

We prepared 15 fictional student questions across English, Spanish, and Vietnamese. We ran three sample questions through our main testing and validation workflow, one in each language.

**Step 4: Automated Validation**

Our Python code checks whether a draft is empty or exceeds the 80-word limit. These checks do not establish whether the information is accurate.

**Step 5: Staff Review**

The prototype exports responses and validation results into `staff_review.csv` to demonstrate a possible review process. In a real system, campus staff would need to verify the responses before sending them to students.

**Workflow Screenshots:** We will include screenshots from our executed Colab notebook showing the student questions, AI-generated responses, and validation results.

## 4. Edge Case Test

### Original vs. Revised AI Response
![Edge Case Test](edge-case-test.png)


We tested challenging student questions to identify situations where AI-generated guidance could be misleading.

One test involved an international student asking about a transcript evaluation and an admissions deadline while waiting for WES processing.

This was an important edge case because incorrect information about university deadlines could affect a student's admission.

We compared responses generated using our original instructions with responses generated using revised instructions.

Our revised prompt emphasized that Gemini should:

- Clearly acknowledge uncertainty when official information cannot be verified.
- Avoid promising extensions or approvals.
- Recommend checking official SJSU resources or contacting the appropriate university office.

The retest demonstrated how more explicit instructions could help make uncertainty clearer. However, the response would still require human verification.

## 5. Oversight and Tradeoff

**Human Oversight**

Our system is designed to generate drafts rather than make final decisions for students.

Automated checks can identify missing or overly long responses, but they cannot guarantee that the information is correct. Campus personnel would need to review important details, particularly questions involving immigration rules, financial aid eligibility, academic policies, and deadlines.

Our prototype simulates this review workflow; it does not send messages to actual SJSU staff or students.

**Tradeoffs**

AI could help students communicate in multiple languages and reduce the effort needed to draft routine responses.

However, AI can make mistakes, provide outdated information, or misunderstand student questions. Human review also requires staff time, which could reduce some of the efficiency benefits.

Our prototype does not connect to official SJSU databases or verified university policy documents.

## 6. Results and Limitations

Our initial tests showed that Gemini could generate responses in English, Spanish, and Vietnamese. The three tested drafts passed our automated checks for missing text and the 80-word limit.

We also observed that revised instructions could encourage clearer acknowledgment of uncertainty in difficult situations.

However, further testing would be needed to evaluate accuracy, language consistency, accessibility, and safety across more student scenarios.

## 7. Future Improvements

A complete version of this project could include:

- A website where students can submit questions.
- Access to verified and regularly updated SJSU information.
- Support for additional languages.
- Stronger accuracy and safety checks.
- A real review system for university staff.

## 8. Project Files

The repository will include our Google Colab prototype notebook, sample execution results, screenshots, and final presentation slides.

All student questions used in the prototype are fictional. No personal student records or API keys are intended to be included.

## Conclusion

Our project demonstrates how generative AI could help make campus services more accessible to students who face language barriers. Although our prototype is not ready for real-world deployment, it provides an initial example of how multilingual AI assistance and human oversight could work together.
