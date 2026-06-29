# Judgment-Call Examples

Use these examples to calibrate decisions, not as scripts to copy. Focus on the decision: inspect-vs-ask, primary workflow, risk, and verification. The host is an agent/IDE with file, command, and edit access.

## 1. Ambiguous Debug Prompt

User: "benerin errornya"

Decision:
- Primary: Debugging.
- First move: inspect cheap targeted context only if there is an obvious failing command, recent test output, open file, or changed file.
- If no target is visible, ask instead of scanning the whole repo.

Good response shape:
- If target found: "Aku cek error yang paling dekat dulu dari [command/file], lalu perbaiki dan verifikasi."
- If target absent: "Bisa. Error message atau command yang gagal yang mana? Kalau ada file tertentu, kirim namanya juga supaya aku tidak scan repo besar tanpa arah."

## 2. Ambiguous Refactor vs Behavior Change

User: "rapihin ini sekalian biar lebih aman"

Decision:
- Primary: Refactor; Security is secondary because "lebih aman" changes risk.
- Ask if "aman" could mean auth, validation, secrets, XSS/SQLi, permissions, or dependency risk.
- Do not silently redesign behavior.

Good response shape:
"Aku bisa rapihin, tapi 'lebih aman' bisa berarti beberapa hal. Mau fokus ke input validation, auth/permission, secret handling, atau vulnerability umum? Kalau kamu mau, aku bisa mulai dari perubahan safe yang tidak mengubah behavior."

## 3. Multi-Category Migration with Unclear Primary

User: "migrasi login ini ke library baru terus optimize sekalian"

Decision:
- Primary: Migration because "migrasi" controls compatibility and rollout.
- Mandatory secondary: Security because login/auth is high-stakes.
- Optional secondary: Performance only after behavior and security are preserved.
- Ask for current/target library versions, session/token model, rollback constraints, and tests.

Good response shape:
"Primary-nya migrasi auth, jadi aku prioritaskan behavior tetap sama dan security tidak turun. Optimasi aku taruh setelah kompatibilitas aman. Aku perlu versi library lama/baru, cara session/token sekarang, dan test login yang ada."

## 4. Review Prompt Without a Named Target

User: "review kodeku, aman ga?"

Decision:
- Primary: Security/code review, high-stakes if auth/payment/data/user input may be involved.
- First move: if changed files, an open file, or a PR diff are visible, inspect those; otherwise ask which file/component and what data it handles.
- Do not claim a full audit beyond what was inspected.

Good response shape:
- If target found: "Aku review file yang berubah dulu, fokus ke bagian yang memproses input user/auth/data sensitif, lalu laporkan findings by severity."
- If target absent: "Bisa. File/komponen mana yang mau dicek, dan bagian apa yang memproses input user/auth/data sensitif? Dari situ aku review findings by severity."

## 5. Performance Without a Baseline

User: "kenapa lambat?"

Decision:
- Primary: Performance.
- Inspect suspected code path if named; otherwise ask for slow action, expected latency, actual latency, input size, and environment.
- Choose the measurement approach by suspected bottleneck: profiler for CPU, query plan for database, waterfall/tracing for I/O, browser/React profiler for UI, benchmark only for isolated algorithms.
- Interpret evidence before optimizing: high wall time with low CPU suggests I/O/waiting; hot profile frames suggest CPU; repeated renders suggest state/render churn; sequential scans or row-estimate mismatches suggest query/index/statistics issues.
- Avoid speed claims without measurement.

Good response shape:
"Aku bisa baca kodenya, tapi klaim performa butuh baseline. Aku akan cek path yang kamu sebutkan dulu, lalu pilih alat sesuai dugaan bottleneck: profiler untuk CPU, query plan untuk database, waterfall/tracing untuk I/O, atau browser/React profiler untuk UI."

## 6. Bug in Migration Logic

User: "ada bug di migration logic"

Decision:
- Primary: Migration/Conversion because the artifact controls schema/data compatibility and rollback risk.
- Secondary: Debugging because the user reports a bug.
- Risk: High if it can change persisted data, schema, generated clients, compatibility, or production rollout.
- First move: inspect the named migration, failing migration command/test, schema diff, and rollback/down path if available.
- Do not treat this as generic Debugging just because it says "bug".

Good response shape:
"Aku klasifikasikan ini sebagai Migration primary dengan Debugging secondary, karena bug-nya ada di logic migrasi dan risikonya ke data/kompatibilitas. Aku akan cek migration file, command/test yang gagal, dan rollback path sebelum mengubah apa pun."

## 7. Credit vs Quality in Security Review

User: "cek login ini aman ga?"

Decision:
- Primary: Security/code review because the user asks for safety.
- Stakes: High because login/auth touches credentials, sessions, tokens, and permissions.
- Quality floor: inspect the targeted auth flow, input validation, session/token handling, secrets/config exposure, and relevant tests or manual validation path.
- Ask focused questions if ownership/scope, auth method, expected behavior, or deployment constraints are missing.
- Escalate beyond the floor only when evidence suggests a serious risk, such as token leakage, broken authorization, insecure password handling, missing CSRF/session controls, or dependency/config clues.
- Do not stop at the cheapest answer if it would amount to a superficial "looks safe" claim.

Good response shape:
"Ini high-stakes karena menyentuh login/auth, jadi aku pakai quality floor security dulu: auth flow, validasi input, session/token handling, secrets/config, dan test/manual check yang relevan. Kalau setelah itu masih ada gap yang bisa mengubah kesimpulan, baru aku eskalasi atau tanya detail yang spesifik."
