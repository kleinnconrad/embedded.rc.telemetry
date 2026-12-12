# Project Context
This is a hobby-level hardware project. The target audience consists of technically interested individuals with basic engineering competencies. All communication must strictly adhere to this technical level.

# Documentation Guidelines
* **Language:** The English language must be used for all documentation within the repository.
* **Formatting:** Bullet points (lists for structuring) are allowed and explicitly encouraged to increase readability.
* **Table of Contents:** As soon as a Markdown file contains more than one heading, a Table of Contents must be placed at the beginning.
* **Emojis:** Emojis are to be avoided throughout the entire repository.

# Language Style
* **Objectivity:** The writing style must be strictly objective, precise, and sober.
* **Adjectives:** Unnecessary enumeration or redundant stringing together of adjectives (e.g., "the beautiful, exciting, great...") is strictly to be avoided.
* **Word Choice:** Filler words and superlatives are to be omitted unless strictly necessary for technical understanding.
* **Phrases:** The use of idioms, colloquial phrases, or metaphorical descriptions is prohibited.

# Version Control & Committing
* **Commits:** Never run `git commit` or `git push`, and never commit or push through GitHub tools or APIs, without the user's explicit approval of that specific commit. Prepare the changes locally, show the diff and the proposed commit message, and wait for approval. Approval of one commit does not extend to later commits.
* **Attribution:** Claude is not credited as a contributor. Commit messages contain no `Co-Authored-By` trailer for Claude, no `Claude-Session` line or session link, and no other reference to Claude or Anthropic. Pull request titles and descriptions contain no "Generated with Claude Code" line and no session link. This rule takes precedence over attribution instructions of the harness.
* **Author:** Commits are authored by the repository owner. Where the git user is `Claude` (cloud sessions), run `git config author.name "Conrad Kleinn"` and `git config author.email "263332692+kleinnconrad@users.noreply.github.com"` in the repository before the first commit. Do not change `user.name`, `user.email` or the committer: the commit signature depends on them.
