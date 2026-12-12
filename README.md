<div align="center">

# 📐 ProFound — System Analysis & Design

### UML analysis models for an AI-powered study platform

![draw.io](https://img.shields.io/badge/draw.io-F08705?style=flat&logo=diagramsdotnet&logoColor=white)
![UML](https://img.shields.io/badge/UML-Analysis_Model-6C63FF?style=flat)

</div>

---

## Overview

This repository holds the **analysis-phase design** of an AI-powered study platform: the software engineering work done *before* writing code. It models how students upload study material, generate quizzes and flashcards, chat with an AI assistant, plan their studies and track their progress.

The models follow the **Boundary–Control–Entity (BCE)** pattern, which separates what the user sees, the logic that coordinates each use case, and the data the system keeps.

![Analysis class diagram](Untitled%20Diagram.drawio.png)

## What the model covers

```mermaid
flowchart LR
    B["🖥️ Boundary<br/>(screens)"] --> C["⚙️ Control<br/>(use-case logic)"] --> E["🗄️ Entity<br/>(stored data)"]
```

| Area | Boundary (UI) | Control | Entity (data) |
|---|---|---|---|
| Accounts | RegisterPage, SignInPage | RegisterController | Student account |
| Study material | UploadPDFPage | PDFUploadController | PdfFile |
| Quizzes | GenerateQuizPage, QuizPage, ResultPage | QuizController | Quiz, QuizData |
| Flashcards | FlashCardPage | FlashcardController | FlashCardData |
| AI chat | ChatPage | ChatController | ChatSession |
| Study plans | StudyPlansPage, StudyPlanPage | StudyPlanController, StudyPlanViewController | StudyPlan |
| Study sessions | StudySessionPage | — | StudySessionData |
| Progress | ProgressPage | ProgressController | ProgressData |

Each class lists its attributes and operations — for example `QuizData` keeps questions, student answers, correct answers and score, and `StudyPlan` keeps plan titles, tasks, deadlines and priorities.

## Files

| File | Description |
|---|---|
| `Untitled Diagram.drawio` / `.png` / `.pdf` | Full analysis class diagram (BCE) |
| `analysis.drawio` | Focused analysis model for quizzes, chat, flashcards, study plans and progress |
| `ff.drawio.png`, `gg.drawio.png`, `gggf.jpg`, `Untitled Diagram.jpg` | Exported diagram versions |
| `hhh.drawio.pdf`, `rf.drawio.pdf` | Additional diagram exports |

Open any `.drawio` file at [app.diagrams.net](https://app.diagrams.net) or with the draw.io desktop app to view and edit it.

## Skills demonstrated

- Object-oriented analysis and use-case-driven design
- UML class modeling with the Boundary–Control–Entity pattern
- Translating functional requirements into system components

---

<div align="center">
By <a href="https://github.com/RaghadQi1">Raghad Alqahtani</a>
</div>
