# Vimchi

Browser-based Vim/Neovim tutor (`github.com/gig3m/vimchi`, public; hosted/developed on sleepwalker at `~/projects/vimchi`).

## Architecture & product decisions

- **Custom Vim engine (`src/vim`):** Chosen over `@replit/codemirror-vim` due to gaps in tag objects, `:m`/`:t`, Vim regex, and timing-dependent dot repeat.
- **Backend:** Go (`server/`, stdlib `net/http`, SQLite) with GitHub OAuth. Guests keep progress in `localStorage` and migrate on first sign-in.
- **LazyVim defaults:** The editor matches LazyVim's option defaults (`ignorecase`, `smartcase`, `scrolloff=4`, `tabstop=2`, `shiftround`, `confirm`, `formatoptions=jcroqlnt`, `splitbelow`/`splitright`, `laststatus=3`, etc.) and keymaps (`H`/`L` for prev/next buffer, `s`/`S` for flash). Where a lesson's behavior differs from plain Vim, include a loud LazyVim-vs-Vim callout.
- **No lesson locking.** Config-literacy unit is optional/quiz-only; plugin variants are one per slot with alternatives in asides.
- **Visual design:** Follows the canonical stub ("Vim Tutor v2.dc.html", Dracula palette).

## Lesson shape & content rules

- **Lean shape (vim-hero granularity):** Teach 1–4 keys per lesson, with intro prose, key cards, one practice challenge, a results screen, and one aside. Split any group larger than ~4 keys.
- **Short practice lines:** ≤ 60 chars so targets stay visible at narrower widths.
- **Multi-line context:** Always ≥ 3 lines in the editor, even for single-line exercises, with targets on other lines so learners move first and learn which motions are line-scoped (`f`/`t`/`;`/`,`/`0`/`$`/quote objects).
- **Never block valid keys:** Do not use `forbid` or punish faster/better Vim motions outside the lesson's scope.
- **Inline expectations:** Show goals inline (ghost text, strike-through, dashed new-line marker) rather than a separate goal pane.
- **Natural starting state:** Rounds start the cursor where a person would naturally be (line start / first non-blank), never pre-placed at the edit column and never pre-set in Visual mode. Teach multi-step flows (`o`, yank→put) via `Round.steps` (`selecting()`, `yanked()`).
- **Visual diagrams:** Use `src/components/diagrams.tsx` where diagrams clarify concepts (e.g., word boundaries, indentation).
- **Validation:** Keep lessons validated by running reference solutions through the engine (`src/lessons/__tests__`).
