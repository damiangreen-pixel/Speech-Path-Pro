# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

SpeechPath Pro is a client-side React SPA for speech-language pathologists to manage a student caseload: student roster, SOAP session notes, lesson planning, session scheduling/calendar, and AI-assisted content generation via the Gemini API. There is no backend — all application data (students, notes, lesson plans, appointments, profile, goal/diagnosis banks) is persisted to a single `localStorage` key, `speechpath_data`, read/written from `App.tsx`.

## Commands

```bash
npm install       # install dependencies
npm run dev       # start Vite dev server on port 3000 (host 0.0.0.0)
npm run build     # production build via Vite
npm run preview   # preview the production build
```

There is no lint, test, or typecheck script configured in `package.json`. To typecheck manually, run `npx tsc --noEmit`. There is no test framework set up in this repo.

### Environment

Set `GEMINI_API_KEY` in `.env.local`. `vite.config.ts` injects it into the client bundle as both `process.env.API_KEY` and `process.env.GEMINI_API_KEY` at build time (via `define`), which `services/gemini.ts` reads as `process.env.API_KEY`. Since this is a purely client-side app, the API key ships in the built bundle.

## Architecture

**Single-container state, prop-drilled everywhere.** `App.tsx` is the sole owner of all application state (students, notes, lessonPlans, appointments, userProfile, availableDiagnoses, availableGoals, and view/navigation/selection state). There is no context provider, reducer, or state library — every piece of state and every mutator callback (`handleUpdateStudent`, `handleAddNewGoal`, etc.) is passed down as props to the top-level view components in `components/`. When adding a feature that needs to read or mutate shared data, thread it through `App.tsx` rather than introducing local/duplicate state in a component.

**Persistence.** Two `useEffect` hooks in `App.tsx` load from and save to `localStorage['speechpath_data']` as a single JSON blob on every relevant state change. Any new top-level state that should persist must be added to both the load-parsing block and the `dataToSave` object.

**View routing.** Navigation is not a router — it's a `View` union type (`types.ts`) driving a `switch` in `App.tsx`'s `renderView()`. `handleNavigate(view, openForm?, keepSelection?)` is the single entry point for changing views; it also resets `selectedStudentIds`/`selectedNoteId`/`preselectedLessonPlanId` unless `keepSelection` is passed. Each view component is remounted on navigation via a `key={...-${viewKey}}` prop trick to force a fresh state per visit.

**Domain model (`types.ts`).** Core entities: `Student`, `SOAPNote`, `SessionAppointment`, `LessonPlan`, `UserProfile`, `Goal`. Most entities extend `AuditFields` (`createdAt`/`createdBy`/`updatedAt`/`updatedBy`) — mutator handlers in `App.tsx` stamp these using `userProfile.name` and `new Date().toISOString()`, so follow that pattern for any new mutation. Notes, appointments, and lesson plans are cross-linked by id (`SOAPNote.studentId`/`groupSessionId`/`lessonPlanId`, `SessionAppointment.studentIds`/`linkedNoteIds`, group sessions share a `groupSessionId` across multiple per-student notes).

**Components (`components/*.tsx`).** Each file is a large, mostly self-contained "page" component for one view (`Dashboard`, `StudentList`, `NoteEditor`, `NoteList`, `LessonPlanner`, `Calendar`, `Home`, `Onboarding`, `ProfileEditor`). They receive full data collections plus callbacks as props and manage their own local UI state (modals, tabs, form state) internally rather than lifting it to `App.tsx`. `Onboarding` gates the entire app — until `userProfile.acceptedTermsDate` is set, `renderView()` always returns `Onboarding` regardless of `currentView`.

**AI integration (`services/gemini.ts`).** All calls go through `@google/genai`'s `GoogleGenAI` client (a fresh client per call via `getClient()`), using model `gemini-3-flash-preview` with structured JSON output (`responseSchema`) for most calls. Functions: `generateLessonPlan`, `generateStimuli`, `helpWithSoapNote`, `analyzeCuingHierarchy`, `predictMilestone`, `generateParentLetter`. Each builds a prompt string with prepended clinical context, then parses `response.text` as JSON — follow the existing pattern of defensive `JSON.parse` with a fallback (see `helpWithSoapNote`) when adding new AI calls.

**Styling.** Tailwind is loaded via the CDN script tag in `index.html` (no Tailwind config/build step, no PostCSS) — classes are used directly inline in JSX. Font Awesome (CDN) supplies icons (`fas fa-*` classes). Print-specific styling for notes/rosters/lesson plans is handled via a large `@media print` block in `index.html` keyed off classes like `.no-print`, `.printable-*`, `.print-only`, `#printable-area`; any new printable view should follow these existing class conventions rather than adding new print CSS elsewhere.

**Module resolution.** `@/*` path alias maps to the repo root (configured in both `tsconfig.json` and `vite.config.ts`). React/ReactDOM/`@google/genai` are also resolvable via an `importmap` in `index.html` pointing at esm.sh, in addition to being normal npm dependencies bundled by Vite.
