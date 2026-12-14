# ORDERFLOW-AI — AGENTS.md

## Mission
Build one complete, secure, readable DevNest capstone: OrderFlow AI (OrderFlow Admin OS + AI Customer Support). Deliver real integrated functionality before training exercises. Owner studies/reviews/debugs the actual code separately. No QA-STUDIO dependency, no unrelated project work. Exam target 28 December 2026, revised dates and acceptance pending TA.

## Read first
- docs/ORDERFLOW_AI_SRS_v1.0.md (submission candidate; freeze after TA approval)
- Existing references: Palatip18/orderflow-admin-os and Palatip18/ai-customer-support. Preserve both original repositories. Inspect their actual code and license/ownership before reusing; previous prototype tests are not evidence of this app.
- Owner delegated ordinary technical design decisions in SRS §12. Do not ask again unless major scope, access, budget, production data, destructive action or school approval is involved.
- Reconcile old UI and documents against SRS; never copy fictional gaming policies or mock stock/payment into the real flow.

## Architecture and code
Next.js, NestJS REST/Swagger, PostgreSQL + Prisma, TypeScript strict, Tailwind/shadcn where suitable, BFF for protected dashboard. Modular monolith; one database and one coherent application. Use small focused modules/functions, meaningful names, readable control flow and consistent formatting. Ponytail/KISS/YAGNI: reuse existing sound code, framework capabilities and simple designs; no gratuitous abstractions, rewrites, agent frameworks, Redis/queue/microservices or new dependencies without demonstrated need. Comments explain invariants and reasons, not obvious syntax. Business logic in NestJS; UI cannot authorize changes. Keep .env.example placeholders and lockfiles, migrations and scripts.

## Product invariants
Real AI interprets Thai conversation and uses scoped tools over approved knowledge and actual store records. Ask before guessing. No hardcoded AI responses in live mode; mocks only for tests/clearly marked simulator. Separate proposed order from explicit customer/staff confirmation; deterministic backend computes price, validates current draft version, reserves stock atomically. AI cannot approve payment or directly mutate stock/permissions. Owner verifies bank transfer manually; exact amount and unique reference, exceptions go to human case. No paid push/broadcast; LINE reply-only with truthful delivery status. Store all actual order/chat/case history in DB; no localStorage as authority. No Facebook/TikTok/Instagram or automatic payment verification in Phase 1.

## Security
Follow SRS SEC/NFR and applicable OWASP ASVS/Web and LLM Top 10 controls. Deny by default, backend auth, secure hash/session, current roles and resource-scoped queries. Isolate stores/customers on every read/write/tool and attachment; LINE channel identity bound server-side, validate raw webhook signature and deduplicate. Validate request/AI output, prevent injection/XSS/CSRF as applicable, constrain CORS, request size, rate limits, deadlines and retries. DB constraints + transactions for inventory, order confirmation, payment and expiry; never negative or duplicate stock effects. Private R2, validated file content/size, authorized short-lived URLs. Secrets server env only, no PII/keys in repo/log/evidence/prompts. Synthetic demo data only. No arbitrary tool access or fabricated price/payment/policy/status. No extra paid calls/deployments without approval. Never claim full security certification from partial tests.

## Work and quality
After TA confirms SRS, derive ERD and Figma revision, then integrated implementation. Keep tests with every vertical slice. Prioritize actual LINE -> AI -> order -> reservation -> payment review -> shipment -> support case/dashboard workflow. Run lint/typecheck/build, migrations/seed, unit, DB/API integration, browser E2E, authorization, duplicate/concurrency and prompt-injection regressions. Real service checks only with authorized credentials and budget. Record PASS/FAIL/BLOCKED/NOT RUN, commit and actual evidence. Do not fake pass or reuse earlier test counts. Fix known Critical/High defects before delivery. Document setup, actual screenshots, API, developer map and known limitations. Ready means all Must and acceptance criteria met, including verified deployment and integrations. If blocked, state exactly what is missing.

## Team handoff
GitHub is source of truth. Claude implementation lead; other agents review/assigned tasks. Inspect latest commit, working tree and open PR; preserve unrelated changes; no force push, destructive reset or unapproved merge. No repeated planning/lesson stops. Report concise Thai summary, exact commit, feature status, tests, blocker and next unfinished Must. Owner reviews real code and discloses AI assistance per course rules.
