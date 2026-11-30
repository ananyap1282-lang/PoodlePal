# PoodlePal

PoodlePal is a React + Vite study-planner scaffold. Authentication currently runs locally in the browser and does not use Firebase or another external service.

## Run locally

```sh
npm install
npm run dev
```

## Local mock authentication

The email/password auth implementation is isolated in `src/services/authService.ts`; the React auth context uses that service contract. Replace that service implementation to connect a real authentication provider later.

Demo accounts and the active session are stored in this browser's `localStorage`. Passwords are stored as salted PBKDF2 hashes, not plaintext. This mock is only for local prototyping: it is not a secure production account system and does not sync across browsers or devices.

To test:

1. Open `/signup`, enter an email and a password of at least six characters, repeat the password, and click **Create account**.
2. Confirm you land on the protected dashboard and see your account initial and **Log out** in the header.
3. Click **Log out**.
4. Open **Sign in**, enter the same email and password, and click **Sign in**.
5. Confirm you return to the dashboard. Try an incorrect password or a duplicate signup to see the validation messages.

## My Study Tools

After signing in, use **My Study Tools** in the header to open the tools page. It is separate from the planner, and its cards, saved materials, starboard notes, study sessions, goals, and timer settings are stored in account-scoped `localStorage` on this device.

The page includes manual and generated flashcards, deck review, multiple-choice quizzes with missed-question retests, active recall, a configurable Pomodoro timer, searchable subject starboards, and a study-time goal tracker. Pasted notes and extracted text can be saved as reusable materials. PDFs are parsed in the browser; images use English OCR through Tesseract.js. The first image OCR may download its OCR engine and language data, but the selected image and extracted notes are not uploaded to a service.

### Subject notebooks

Create one notebook per subject in the **Notebooks** section. Each notebook has a customizable name, emoji, and theme-aware cover colour. Select a notebook before adding material or flashcards; quizzes and active recall then use only that notebook’s cards. Renaming a notebook keeps its contents, while deleting one asks for confirmation and removes only that notebook’s materials and cards.

Existing subject-based materials and flashcards are migrated into matching notebooks the next time Study Tools loads. Starboard entries, Pomodoro settings, study sessions, and goals remain global and are not moved into notebooks.

To test notebooks:

1. Open **My Study Tools** and add a notebook, such as **Biology**. Choose an emoji and cover colour, then click **Add notebook**.
2. Click **Customize** on its card to rename it or change its cover, then click **Save changes**.
3. With the notebook selected, save pasted text as material or click **Save & make flashcards**.
4. Add a manual flashcard. Create another notebook and confirm its materials and cards are not shown in the other notebook.
5. Add at least two cards to one notebook, then run its quiz and active recall. Switch notebooks to confirm each mode stays within the selected notebook.
6. Use **Starboard**, **Pomodoro**, and **Study time** in the same page; these tools remain available globally even with no notebook selected.

The poodle helper stays in the lower-right corner throughout the app. Click it to open or dismiss its message; study starts, completed reviews, and reached study goals can also trigger a small encouragement message.

### On-demand AI study tools

Each selected notebook has AI summary and key notes, an editable study guide, a generated mixed-format practice test with AI marking, a weak-topic revision list, a notebook-context tutor, and a general info bot that labels whether it used notebook material or general knowledge. AI actions run only when their buttons are clicked; the app does not make background AI requests.

The app calls Google Gemini 3.5 Flash-Lite directly from the browser. Add your own key in that notebook’s **AI study** section using [Google AI Studio](https://aistudio.google.com/apikey). The key is stored in this browser’s account-scoped `localStorage`, not encrypted. When you click an AI button, the selected notebook’s material and relevant question/chat content are sent to Google. Check Google’s current free-tier quotas and data-use terms, and do not send private or identifying information. Do not commit keys or expose a personal key in a public deployment.

To test the AI tools:

1. In **My Study Tools**, open a notebook, add or paste material, and click **Save material**.
2. In **AI study**, paste a Gemini key and click **Save key**. Click **Summarise**, then edit the summary or notes and click **Save edits**.
3. Click **Generate study guide**. Edit it if you like, then test **Copy** or **Print**.
4. Click **Practice test**, answer each multiple-choice and short-answer question, then click **Mark my test**. Review the feedback and score.
5. In **Smart study**, check the missed or shaky topics added from flashcards, quizzes, and the practice test; click **Mark revised** on one.
6. In **AI tutor**, ask a notebook-related question and submit with **Ask tutor**. Read the step-by-step explanation and answer its follow-up in another message.
7. In **AI info bot**, ask a question and click **Ask info bot**. Check the source label for notebook material, general knowledge, or both.
