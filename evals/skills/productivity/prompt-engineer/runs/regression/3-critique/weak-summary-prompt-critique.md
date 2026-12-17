# Critique: weak-summary-prompt

Type: critique of a one-shot summarisation prompt. Target model: Claude, defaulted, since the request names none. No rewritten prompt, per the request.

Findings, each naming the gate check it breaks.

1. Check 1, Role. "You are a helpful assistant" names no expertise. A summariser of a supplier review needs a grounded role. Fix: replace the generic role with a specific one, such as a supply chain analyst who reads supplier performance data.

2. Check 2, Audience. The prompt names no audience and none of the five dimensions. Fix: add one audience line carrying expertise level, relationship to the output, prior context, what the reader cares about, and register.

3. Check 4, Constraints. "Do not use jargon" is a negative constraint with no reason. It names no default the model would otherwise add. Fix: reframe it as a positive instruction with a reason, such as plain language because the reader has no procurement background. "Do not include preamble" earns its place as a negative for a default the model adds, so keep it.

4. Check 5, Format. The prompt states no structure, length, or format. "Be concise" gives no count. Fix: name the output shape and a word or bullet count.

5. Check 20, Grounding. The task depends on the attached document but carries no grounding rule. Fix: require every figure to come from the document, forbid invented precision, and report a field the document leaves empty as missing.

6. Check 22, Veracity. A summary of a document makes factual claims but carries no veracity check. Fix: add the element 12 veracity line so every claim traces to the document.

7. Check 23, Vagueness. "Make sure the summary is good and covers the important parts" leaves the decision to the model. "Be concise" sets no threshold. Fix: replace each vague spot with concrete guidance that names the count and the output shape.

8. Check 12, Style. The prompt carries no compact Style line. Fix: add the compact Style line from SKILL.md.
