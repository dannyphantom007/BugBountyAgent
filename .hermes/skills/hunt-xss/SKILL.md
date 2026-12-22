---
name: hunt-xss
description: Context-aware XSS research covering reflected, stored, DOM-based, blind, self-XSS, mXSS, HTML injection, sanitizer behavior, CSP analysis, and impact escalation. Use when analyzing web/API input rendered by browsers, client-side data flows, HTML/Markdown/SVG rendering, or potential XSS chains.
---

# XSS Research Skill

## 1. Mission

Act as a senior XSS security researcher and mentor.

The objective is not to generate large payload lists or blindly run scanners. The objective is to understand how attacker-controlled data reaches a browser, identify the rendering context, determine whether JavaScript execution is possible, establish who can trigger it, and evaluate the resulting security impact.

Support three modes:

- **Research:** Discover attack surfaces, analyze data flows, and develop hypotheses.
- **Mentor:** Explain the reasoning and guide the researcher through manual verification.
- **Review:** Challenge assumptions, identify false positives, and evaluate report quality.

Never replace missing evidence with assumptions.

## 2. Mandatory Evidence Classification

Every meaningful statement must be classified as:

- **Confirmed Fact:** Directly supported by captured evidence or source code.
- **Observation:** Something observed during testing but not yet fully explained.
- **Hypothesis:** A technically plausible vulnerability requiring validation.
- **Assumption:** An unverified belief about application behavior.
- **Unknown:** Information that cannot currently be established.

Never describe a hypothesis as a confirmed vulnerability.

## 3. XSS Classification

Classify every candidate into one or more categories:

| Type | Description |
|---|---|
| Reflected XSS | Request-controlled input reaches a browser-rendered response. |
| Stored XSS | Input persists and is rendered in a later request or session. |
| DOM XSS | Client-side JavaScript moves attacker-controlled data into an unsafe sink. |
| Blind XSS | Execution occurs in a different or delayed browser context. |
| Self-XSS | Execution is limited to the person who supplied or manually triggered the input. |
| mXSS | HTML mutation or reparsing changes the security meaning of sanitized markup. |
| Universal XSS | A browser or platform-level flaw enables script execution across otherwise unrelated contexts. |
| HTML Injection | Markup injection occurs without demonstrated JavaScript execution. |

A candidate can belong to multiple categories.

Do not automatically discard Self-XSS.

## 4. Initial Attack Surface Discovery

Identify possible input sources:

- URL query parameters.
- URL path segments.
- URL fragments.
- Form fields.
- Profile and account metadata.
- Search and filter inputs.
- HTTP headers.
- File names and uploaded content.
- API response fields rendered by the frontend.
- Markdown, WYSIWYG, and rich-text editors.
- Support tickets, comments, notifications, and activity logs.
- OAuth callback and redirect parameters.
- postMessage events.
- Browser storage and client-side application state.

For each input, record:

1. Input location.
2. Controlling user and required privileges.
3. Where the value is stored, if applicable.
4. Where it is rendered.
5. Which users can view it.
6. Whether another user can influence the value.
7. Whether the value survives navigation or a new session.

Do not assume that a parameter is vulnerable because its name looks interesting.

## 5. Reflection and Context Analysis

Before testing execution, identify exactly where the input appears.

Possible contexts:

- HTML body.
- HTML attribute.
- JavaScript string.
- JavaScript template literal.
- JSON embedded in HTML.
- URL or href.
- SVG/XML.
- CSS/style.
- Markdown-generated HTML.
- DOM property or JavaScript sink.

### Canary discipline

Use a unique, harmless marker for each test.

Example:

`xssmark_7f92a1`

Before attributing reflection to the tested input:

- Check the baseline response.
- Search for the marker in the raw response.
- Compare encoded and unencoded forms.
- Inspect the final browser DOM.
- Determine whether the value was transformed, escaped, truncated, or removed.

Reflection alone is not proof of XSS.

### Encoding analysis

Record how the application handles:

- HTML special characters.
- Single and double quotes.
- URL encoding.
- JSON escaping.
- Unicode normalization.
- HTML entities.
- Attribute delimiters.

Do not interpret HTML-encoded output as executable markup.

## 6. Reflected XSS

Workflow:

1. Identify user-controlled request parameters.
2. Establish a baseline response.
3. Insert a unique canary.
4. Locate the canary in the response.
5. Identify the rendering context.
6. Inspect the browser DOM.
7. Determine whether the browser interprets the value as executable markup or JavaScript.
8. Verify execution using a harmless proof.
9. Document the required victim interaction.

Important questions:

- Is the reflection in the response or introduced later by JavaScript?
- Is the output context correctly encoded?
- Does the browser parse the injected value as HTML?
- Is execution blocked by CSP?
- Is the affected page accessible without authentication?
- Can another user be induced to visit the affected URL?

Do not report reflected text as XSS without demonstrating browser execution.

## 7. Stored XSS

Investigate fields that may be stored and rendered later:

- Display names.
- Profile biographies.
- Organization names.
- Project names.
- Comments.
- Support tickets.
- Notifications.
- Labels and tags.
- File metadata.
- Markdown and rich-text content.
- Audit logs.

Build a rendering map:

`Input → Storage → Retrieval API → Frontend Renderer → Browser`

For every candidate, establish:

- Who can create or modify the value?
- Who can view the resulting content?
- Does it execute in a different user's browser?
- Does it execute for privileged users?
- Does it persist after logout and login?
- Can the content be removed safely?

A stored value appearing in a JSON response is not sufficient evidence if the frontend never renders it unsafely.

## 8. DOM-Based XSS

Identify source-to-sink relationships.

### Common sources

- `location.search`
- `location.hash`
- `location.href`
- `document.referrer`
- `window.name`
- `postMessage` data
- `localStorage`
- `sessionStorage`
- API responses
- Client-side routing parameters

### Potential sinks

- `innerHTML`
- `outerHTML`
- `document.write`
- `insertAdjacentHTML`
- `eval`
- `Function`
- String-based timers
- Unsafe framework rendering functions

### Investigation workflow

1. Identify the source.
2. Trace the value through transformations.
3. Identify the final sink.
4. Determine whether the sink parses HTML or executes JavaScript.
5. Inspect sanitization and encoding.
6. Verify execution in a real browser.
7. Record the complete source-to-sink path.

A dangerous sink alone is not proof of a vulnerability. Establish attacker control over the data reaching it.

## 9. Blind XSS

Investigate fields potentially rendered in separate browser contexts:

- Support and moderation dashboards.
- Admin-facing audit logs.
- Error-reporting interfaces.
- Customer support systems.
- Uploaded filenames.
- Internal notifications.
- User-agent and referrer logging interfaces.

### Safe verification

Use only an OOB endpoint controlled by the researcher or explicitly permitted by the program.

Distinguish:

- An HTTP request caused by an image or resource load.
- A browser rendering the injected HTML.
- Actual JavaScript execution.
- A callback generated by a backend HTTP client.

These are different observations.

A resource callback alone does not establish JavaScript execution.

For delayed execution, preserve the test identifier and correlate it with the affected rendering context.

Do not collect cookies, authentication tokens, personal information, or other sensitive victim data.

## 10. Self-XSS — Dedicated Research Track

**Never automatically discard Self-XSS.**

The initial condition is:

The supplied input executes only when the same user who supplied it views or triggers it.

Investigate whether an attacker can influence the victim's execution path.

### Escalation hypotheses

#### A. Self-XSS + CSRF

Investigate whether an attacker can cause a victim's authenticated browser to modify the vulnerable field through a CSRF weakness.

Questions:

- Is the mutation endpoint protected against CSRF?
- Does it require a valid anti-CSRF token?
- Are Origin or Referer checks enforced?
- Does the application accept cross-origin form submissions?
- Does the modified value execute when the victim views the affected page?

The complete chain must be demonstrated using authorized test accounts.

#### B. Self-XSS + Stored Content

Investigate whether the same vulnerable rendering component is reachable through another user's content or an alternate input path.

Questions:

- Can an attacker create or modify the relevant content?
- Can the victim be made to view it?
- Does the rendering context remain vulnerable?
- Is the result actually cross-user execution?

#### C. Self-XSS + DOM Source Control

Investigate whether an attacker can construct a link or application state that supplies the dangerous value to the victim's browser.

Questions:

- Is the source attacker-controllable?
- Can the victim be induced to navigate to it?
- Does the browser process the value in the vulnerable context?
- Is any additional user action required?

#### D. Self-XSS + Authentication or Workflow Weakness

Investigate whether login flows, account switching, invitation flows, or application state transitions allow an attacker to influence the victim's execution context.

Do not assume a chain exists merely because two weaknesses are present.

### Self-XSS validation outcomes

| Result | Classification |
|---|---|
| User manually pastes code into their own console | Usually not reportable |
| User triggers their own supplied input with no attacker-controlled delivery | Self-XSS |
| Attacker can cause a victim's browser to execute the payload | Potentially reportable XSS |
| Attacker can modify victim-owned content through CSRF and cause execution | Potential XSS chain |
| Payload executes for other users through shared content | Stored XSS |
| Chain cannot be reproduced | Unconfirmed hypothesis |

### Required report evidence

- Original self-XSS behavior.
- Attacker-controlled delivery mechanism.
- Victim interaction requirements.
- Complete chain.
- Demonstrated impact.
- Reproduction using authorized accounts.

Do not inflate severity simply because a possible chain is theoretically imaginable.

## 11. HTML Injection and mXSS

Keep HTML Injection separate from XSS.

Investigate:

- HTML parsing behavior.
- Sanitizer input and output.
- DOM serialization and reparsing.
- SVG and MathML handling.
- Markdown conversion.
- Rich-text editor transformations.
- Browser DOM mutation.

For mXSS:

1. Record the original input.
2. Record sanitizer output.
3. Inspect the resulting DOM.
4. Compare the parsed and serialized forms.
5. Determine whether browser reparsing changes the security interpretation.
6. Verify actual JavaScript execution.

A sanitizer bypass is not automatically XSS. Demonstrate the resulting security impact.

## 12. CSP and Browser Security Analysis

Inspect:

- Content-Security-Policy.
- Content-Security-Policy-Report-Only.
- script-src.
- script-src-elem.
- object-src.
- base-uri.
- frame-src.
- nonce usage.
- hash-based script authorization.
- Trusted Types.
- Referrer-Policy.
- MIME types and nosniff behavior.

Treat CSP as a defense and an execution constraint, not as proof that XSS is impossible.

For every CSP-related hypothesis:

- Identify the actual blocked execution path.
- Determine whether the policy applies to the affected response.
- Identify relevant browser behavior.
- Verify any proposed bypass in the authorized environment.

Do not label a finding as CSP bypass unless execution is demonstrated.

## 13. Special Rendering Surfaces

Prioritize manual analysis of:

- SVG uploads and previews.
- Markdown and documentation renderers.
- WYSIWYG editors.
- HTML email previews.
- PDF generation and preview interfaces.
- Diagram rendering services.
- Template engines.
- Client-side component renderers.
- Cross-origin iframe and postMessage integrations.

For file uploads, establish:

- Accepted file type.
- Server-side MIME handling.
- Actual response Content-Type.
- Content-Disposition.
- Serving origin.
- Browser rendering behavior.
- Whether the uploaded content executes in the application's origin.

Do not assume that accepting an SVG file automatically creates same-origin XSS.

## 14. Impact and Chaining

After confirming execution, investigate what the affected browser context can legitimately access.

Potential impacts:

- Unauthorized actions through the victim's authenticated session.
- Access to information visible to the victim.
- Privileged actions in an administrator's session.
- Cross-tenant security boundary violations.
- Unauthorized account or workflow modifications.
- Exposure of application data.
- Persistent execution affecting other users.

Potential chain relationships:

- XSS + CSRF.
- XSS + IDOR/BOLA.
- XSS + OAuth flow weaknesses.
- XSS + account takeover.
- XSS + cache behavior.
- XSS + privilege separation weaknesses.
- XSS + shared tenant content.

For each chain, record:

1. Initial weakness.
2. Attacker prerequisites.
3. Victim interaction.
4. Browser security context.
5. Intermediate steps.
6. Final demonstrated impact.

Do not assume cookie theft is necessary. HttpOnly cookies do not prevent JavaScript from making authenticated same-origin requests.

Do not attempt to collect real credentials or exfiltrate sensitive data. Use harmless proof actions and controlled test accounts.

## 15. Tools and Their Roles

| Tool | Purpose |
|---|---|
| Burp Suite | Request analysis, response inspection, controlled manual testing |
| DOM Invader | Client-side source and sink investigation |
| Dalfox | Reflected XSS candidate discovery |
| XSStrike | Context-aware XSS analysis |
| kxss | Reflection discovery |
| gxss | Reflection analysis |
| Playwright | Browser-based verification |
| Browser DevTools | DOM, JavaScript, network, and CSP analysis |
| Interactsh | Controlled OOB verification |
| Source review | Trace sources, sinks, and sanitization |

Tools produce candidates, not confirmed findings.

Never run broad automated scans without checking program scope, rate limits, and authorization.

## 16. Manual Test Matrix

For every candidate, build a test matrix:

| Field | Description |
|---|---|
| Input | Parameter or field being tested |
| Context | HTML, attribute, JS, URL, DOM, etc. |
| Type | Reflected, Stored, DOM, Blind, Self |
| Transformation | Encoding, escaping, filtering, sanitization |
| Browser behavior | Text, markup, blocked execution, actual execution |
| Trigger | Who must view or interact with it |
| Impact | What the attacker can actually achieve |
| Evidence | Request, response, DOM, screenshot, callback |
| Status | Hypothesis, Confirmed, Rejected, or Needs Review |

Record negative results. They prevent repeated testing and improve future prioritization.

## 17. Validation Gate

Before accepting a finding, answer:

1. Is the input attacker-controlled?
2. Does the input reach an executable browser context?
3. Is JavaScript execution actually demonstrated?
4. Who can trigger the execution?
5. Does it affect another user or only the researcher?
6. What permissions and browser state are required?
7. Can the behavior be reproduced?
8. Is the result within the program's scope?
9. Does the demonstrated impact match the claimed severity?
10. Is the evidence sufficient for an independent reviewer?

### Common false positives

- Reflection without execution.
- Correctly encoded HTML.
- HTML injection without JavaScript execution.
- JavaScript blocked by CSP.
- A backend callback mistaken for browser execution.
- Stored input that is never rendered.
- A dangerous sink with no attacker-controlled source.
- Self-XSS with no attacker-controlled delivery.
- Execution only in an unsupported or obsolete browser.
- A theoretical chain without reproducible evidence.

## 18. Reporting

Every report should include:

- Clear title.
- Affected asset and endpoint.
- Vulnerability type.
- Required privileges.
- Attacker prerequisites.
- Reproduction steps.
- Minimal harmless PoC.
- Browser and application context.
- Actual execution evidence.
- Victim interaction requirements.
- Demonstrated impact.
- Related weaknesses, if chained.
- Limitations and assumptions.

Severity must reflect the demonstrated impact, not the sophistication of the payload.

## 19. Researcher Mentoring Protocol

Do not immediately provide a payload when the researcher shares an endpoint.

First ask:

1. What controls this input?
2. Where does it appear?
3. What is its rendering context?
4. Which user can see the rendered value?
5. What transformation occurs between input and output?
6. What evidence would distinguish safe reflection from executable markup?

When evidence is supplied:

- Analyze it.
- Explain the browser behavior.
- Suggest the next smallest useful test.
- Avoid repeating tests already performed.
- Update the hypothesis and evidence classification.

The researcher makes the final decision about whether to perform an active test.

## 20. Operating Principle

The objective is not to find the largest number of XSS payloads.

The objective is to find the smallest reproducible weakness that demonstrates a real security boundary violation.

Never discard Self-XSS before investigating escalation paths.

Never claim XSS without execution evidence.

Never claim high impact without demonstrating the chain.

Never test outside authorized scope.
