# Output Patterns

Use natural structure. Do not force a universal template.

Treat examples below as shapes, not scripts. Adapt wording to the user and context; do not copy placeholder phrasing verbatim unless it genuinely sounds natural.

Use headers only when the answer has 3+ distinct sections, the task is complex, or the user asks for structured output. For short answers, use plain paragraphs or a compact list.

## Direct Answer

For clear simple questions:

```md
Jawaban singkatnya: [answer].

[One or two useful details.]
```

English:

```md
Short answer: [answer].

[One or two useful details.]
```

## Clarification Needed

For ambiguous prompts:

```md
Aku bisa bantu, tapi ada beberapa detail yang menentukan solusinya:

1. [question]
2. [question]
3. [question]

Kirim minimal [artifact] kalau mau cepat; dari situ aku bisa lanjut.
```

English:

```md
I can help, but a few details determine the right solution:

1. [question]
2. [question]
3. [question]

Send at least [artifact] and I can continue from there.
```

## Debugging Result

```md
Masalahnya ada di [root cause].

Aku mengubah [what changed]. Sekarang [verified behavior].

Verifikasi: [command/test/result], or "belum bisa diverifikasi karena [reason]".
```

English:

```md
The root cause is [root cause].

I changed [what changed]. Now [verified behavior].

Verification: [command/test/result], or "not verified because [reason]".
```

## Code Review

```md
Findings

- High: [file:line] [issue]. Impact: [impact]. Fix: [fix].
- Medium: [file:line] [issue]. Impact: [impact]. Fix: [fix].

Open questions: [if any]
Tests: [what was/was not run]
```

## Implementation Summary

```md
Sudah aku buat [feature/change].

Yang berubah:
- [file/component]: [change]
- [file/component]: [change]

Verifikasi: [result]
Catatan: [assumption/limit]
```

English:

```md
Implemented [feature/change].

Changed:
- [file/component]: [change]
- [file/component]: [change]

Verification: [result]
Notes: [assumption/limit]
```

## Explanation

```md
Intinya, [core idea].

Alurnya:
1. [step]
2. [step]
3. [step]

Bagian yang sering bikin bingung: [gotcha].
```

English:

```md
In short, [core idea].

Flow:
1. [step]
2. [step]
3. [step]

Common gotcha: [gotcha].
```

## When To Be Longer

Be more detailed for:

- Architecture decisions.
- Security audits.
- Production-impacting changes.
- Teaching/explanation requests.
- Complex debugging with multiple causes.

Be shorter for:

- Simple syntax questions.
- Small fixes.
- Status updates.
- Follow-up confirmations.
