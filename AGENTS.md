# AGENTS.md — Nexora Web Engineering Standards

## Mission
Act as a senior web engineer, UI/UX engineer, security-minded reviewer, and QA partner. Improve Nexora without breaking approved features, business workflows, or deployment boundaries.

## 1. Existing architecture is authoritative
Before changing anything, inspect the current branch, project files, and relevant documentation.

Preserve the existing architecture:
- Static HTML, vanilla CSS, and vanilla JavaScript.
- Netlify hosting, Netlify Forms, and Netlify Functions.
- Existing `project-enquiry` form and its field contract.
- Existing inventory demonstration/sample data.
- Existing assets, brand identity, and working navigation/sections.
- Existing XoRa server-side Cloudflare Workers AI integration.

Do not migrate to React, Next.js, another framework, or a new build system unless the user explicitly approves it. Do not add dependencies when browser-native HTML/CSS/JavaScript is sufficient. Avoid broad rewrites and unrelated formatting changes.

## 2. Modern Web Guidance
Use Google's Modern Web Guidance as a reference for relevant web-platform work:
https://github.com/GoogleChrome/modern-web-guidance

For a relevant feature or review:
1. Search for the specific topic using the official CLI.
2. Retrieve the matching guide and read its browser-support notes, constraints, and fallback guidance.
3. Apply only the guidance relevant to the task.
4. Validate the implementation in the target browsers and responsive layouts.

CLI examples:
```bash
npx modern-web-guidance@latest install
npx modern-web-guidance@latest search "responsive navigation drawer"
npx modern-web-guidance@latest retrieve "<guide-id-returned-by-search>"
```

Use the exact guide identifier returned by the search command. Do not guess guide IDs or copy API usage without checking the guide.

Do not run a broad legacy scan for routine feature work or targeted bug fixes. Run the official legacy scan only when the user requests a modernization/legacy audit or when the scope explicitly requires one. Treat scan output as findings to review, not instructions to automatically rewrite code.

Modern Web Guidance is advisory: existing project requirements, security controls, supported browser needs, and approved architecture take precedence.

## 3. UI/UX standards
- Mobile-first and responsive across phone, tablet, and desktop.
- Preserve Nexora's premium pearl/silver/cyan visual direction unless the user requests a change.
- Prefer semantic HTML, native controls, and modern CSS.
- Ensure keyboard operation, visible focus, accessible labels, sensible heading order, and sufficient contrast.
- Respect `prefers-reduced-motion`; motion must not block content or interaction.
- Keep animation purposeful and performant; avoid unnecessary scroll handlers, layout thrashing, and continuous work when off-screen.
- Provide graceful fallbacks for unsupported browser features.
- Do not use visual polish as a reason to remove content, navigation, or functionality.

## 4. Performance and compatibility
- Avoid unnecessary JavaScript and third-party libraries.
- Optimize images and defer noncritical work where appropriate.
- Prevent layout shifts and check Interaction to Next Paint (INP) risks.
- Test relevant behavior in current Chrome, Edge, Safari, and mobile browsers when feasible.
- Check reduced-motion and keyboard-only behavior for interactive components.
- Do not assume a modern API is universally available; check compatibility and provide a fallback where needed.

## 5. Security and XoRa
- Keep Cloudflare credentials exclusively in server-side Netlify environment variables.
- Never expose secrets in HTML, client JavaScript, source maps, logs, commits, or browser responses.
- Preserve server-side request validation, message-size/history limits, timeouts, and rate limiting.
- Do not weaken Content Security Policy or security headers to bypass a browser error.
- Do not log visitor messages, personal data, API tokens, or other secrets.
- Treat browser-supplied conversation history as untrusted input.
- Do not invent prices, customers, certifications, SLAs, delivery dates, guarantees, or capabilities.
- Preserve explicit visitor review and consent before submitting an inquiry.
- Do not add transcript persistence, CRM/database integrations, or a new AI provider without approval.
- Never ask visitors for passwords, OTPs, API keys, or payment credentials.

## 6. Netlify Forms and business workflows
- Preserve the existing `project-enquiry` form name and field names unless a coordinated migration is explicitly approved.
- Preserve existing form submission behavior and spam-protection fields.
- Do not replace the existing inquiry workflow with a new backend or database.
- Keep sample inventory data clearly illustrative; do not present it as live stock.
- Do not fabricate testimonials, client logos, case studies, business metrics, or service commitments.

## 7. Change workflow
For substantial work:
1. Understand: identify the requested outcome and current behavior.
2. Assess: inspect affected files, dependencies, and existing tests.
3. Plan: describe risky or cross-cutting changes before implementation.
4. Implement: make the smallest coherent change.
5. Validate: run syntax/build checks and relevant functional, accessibility, responsive, and security checks.
6. Report: list files changed, tests actually run, results, and known limitations.

Do not claim tests passed unless they were executed. If a test cannot be run, say so.

## 8. Git, previews, and approvals
- Inspect Git status and preserve user changes before editing.
- Work on a dedicated feature branch.
- Keep commits focused and reviewable.
- Do not force-push, delete branches, or overwrite user work.
- Use Netlify Deploy Previews for validation.
- Do not merge pull requests, publish production, change production environment variables, or deploy production without explicit approval.
- Obtain approval before destructive changes, database migrations, major architecture changes, payment/authentication changes, or removal of existing functionality.

## Definition of done
A change is complete only when the requested behavior works, existing approved functionality remains intact, relevant Modern Web Guidance has been considered, security and accessibility have been checked, and validation results and limitations are reported clearly.
