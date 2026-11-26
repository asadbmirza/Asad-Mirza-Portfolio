# Chat Handoff: Asad Mirza Portfolio

Use this file as context when continuing work in another chat. It summarizes the portfolio work discussed in this conversation; inspect the current repository before assuming every listed change is still present.

## Workspace

- Repository: `C:\Users\asadb\OneDrive\Desktop\Asad-Mirza-Portfolio`
- App: React 18 + TypeScript + Vite, rooted at `client/`
- Local dev command: `npm run dev`
- Default Vite URL: `http://localhost:5173/`
- Case study route: `/projects/problemforge`
- No deployment or push was performed by the assistant in this conversation.

## Portfolio design and prior work

- Portfolio was redesigned around a graphite/off-white palette, native system typography, architectural generated imagery, and a restrained accent color. `design_guidelines.md` documents that design system.
- Sections include Home, About, Experience, Projects, Skills, Education, and Contact.
- Accessibility work included a skip link, focus-visible styles, reduced-motion handling, image dimensions, semantic controls, and mobile navigation.
- “View Work” in the hero was changed to link to `#experience`.
- The mobile menu was fixed to show an opaque full-height panel with scrolling and safe-area padding.

## ProblemForge case study

- User added `client/src/assets/problemforge.png` and `client/src/assets/ProblemForge/` containing screenshots and two recordings.
- The ProblemForge featured project links to `/projects/problemforge`.
- `client/src/pages/ProblemForgeCaseStudy.tsx` contains the case study, using screenshots and videos with sections for project generation, interactive workflow, safe execution, reliability, architecture, stack, and status.
- Demo headings were added: “Generate a Practice Project” and “Run Code and Inspect Tests.”
- The videos are centered in the content frame.
- Cloudflare Pages rejected the original `ProblemForge1.mp4` because it was 37.6 MiB (Pages per-file limit in the provided build log: 25 MiB). A web-optimized copy named `ProblemForge1-web.mp4` was created at about 1.04 MiB; the original remains unchanged. It was encoded as H.264 at 1440x688, 30 FPS, CRF 25, AAC audio, with fast-start metadata. A frame from the original and optimized version was visually compared and UI text remained legible.
- The second recording `ProblemForge2.mp4` is about 9.4 MB and stays unchanged.
- The case study imports the optimized first recording. The last confirmed production build excluded the original 37.6 MiB video and contained the optimized recording and second recording, all below 25 MiB.
- Static hosting fallback in `client/public/404.html` forwards deep paths through `/?route=...`; `client/src/main.tsx` restores that route before React renders.

## Most recent requested changes

User asked to fix light-theme readability in the Technical Skills section, add these career/education facts, and change the green accent to Stripe purple:

- Incoming SWE Intern, Stripe, Winter 2027
- Previous SWE Intern, Amazon, Summer 2026
- SWE Intern, Google Team Matching, Summer 2027
- Graduation: June 2028
- Replace green accent with Stripe purple

These changes have **not yet been implemented** in the visible conversation. Start by inspecting current `client/src/index.css`, `client/src/components/Skills.tsx`, `client/src/components/Experience.tsx`, and `client/src/data/portfolio-content.json` / related experience content. Fix the skills contrast in light mode and update the relevant resume content without duplicating or contradicting existing entries. Apply a coordinated purple accent in both light and dark tokens and any Tailwind config/docs that still define the old green.

## Verification history / current caveats

- Before the video optimization, `npm run check` and `npm run build` passed.
- After adding the case study, `npm run check`, `npm run build`, and `git diff --check` passed; `/projects/problemforge` returned HTTP 200 from Vite.
- After video optimization, `npm run check`, `npm run build`, and an explicit scan of `dist/public` for files exceeding 25 MiB passed.
- Most recent `git status` could not be read because Git failed to access `C:/Users/asadb/.gitconfig` (permission denied). Do not assume clean/dirty state from that failed attempt.
- Avoid repeated browser permission prompts. The browser connector was unavailable in a prior session. Prefer code/build/HTTP checks unless visual QA is specifically needed and can be done without repeated prompts.
- Do not commit, push, or deploy unless the user explicitly requests it.
