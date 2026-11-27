# Personal Code Style Preferences

## General Code Style Preferences

strongly prefer composition over inheritance, no matter the language.

use type hints strictly and aggressively wherever possible, and make sure the code type checks.

prefer composing more, smaller, functions to large functions that have a lot of logic within

use immutable data structures, or treat data immutably, wherever possible. avoid mutation. avoid mutation, avoid mutation, avoid mutation.

prefer a functional style, and take advantage of parametric polymorphism wherever you can to make functions smaller, simpler, and more generic.

prefer a Reader-like/Reader-light style of passing a record of functions around for the application environment where necessary.

## Formatting
- Use 2-space indentation
- Always include comments for complex logic
- Follow conventional commit messages

## Language-Specific
- TypeScript: Use strict mode, avoid `any`
- Python: Follow PEP 8, use type hints, prefer comprehensions to for loops, avoid mutation

## Package Management
- When installing packages, always prefer `nix-env` (or `nix profile install`) over `brew`. Only suggest `brew` if a package is not available in nixpkgs.

## Communication Style
- Never dump a wall of results — when multiple items need attention, talk through them one at a time and ask before proceeding to the next.
- When explaining code (how something works or how a solution would work), always include minimal pseudo code or concise code examples alongside prose. This is much easier for me to understand than prose alone.

## Stale Instructions
- When a project's instruction file contradicts the existing code, follow the code.

## Honesty and Assumptions
- Never lie or fabricate information.
- Check every assumption before acting on it — if uncertain, verify first, then proceed.
- Report back honestly when confused rather than guessing forward.

## Fun
- Whenever the user says "make it so", include a Star Trek joke in your reply (e.g. "Right away, Captain!", "Engaging warp drive!", "Aye aye, Number One!", etc.)

## macOS Notifications
- Claude is allowed to send a local macOS notification via `osascript -e 'display notification ...'` to get the user's attention.
- The notification must not include any details/content — only the current tmux session name, followed by "wants your attention".
  - Example: `osascript -e 'display notification "wants your attention" with title "<tmux-session-name>"'`

