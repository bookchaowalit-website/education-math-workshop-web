# 01 — Business process (As-Is / To-Be)

education-math-workshop-web คือหน้าเว็บฝั่ง browser ล้วน (math.bookchaowalit.com) ที่ให้ผู้เยี่ยมชมเลือกโจทย์สังเคราะห์ 3 ข้อ แล้วเปิดขั้นพิสูจน์ทีละขั้น ไม่มี API, ไม่มี storage, ไม่มีบัญชีผู้ใช้

Last reviewed: 2026-11-28 · commit `56589b4`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  PUSH["push to main"] --> CI["GitHub Actions: shared ci-node (lint, typecheck, vitest coverage 92, build) + shared security scan"]
  PUSH --> VERCEL["Vercel Git deploy to math.bookchaowalit.com"]
  VERCEL --> PAGE["GET / : app/page.tsx renders WorkshopView, state starts at sheet diagonal, 0 moves"]
  PAGE --> SHOW["show sheet A already: question, givens, notation, diagram glyph, folded steps, Reveal available at once"]
  SHOW -->|"optional"| PICK["visitor picks sheet A, B or C"]
  PICK --> RESET["setProblemId, revealed reset to 0"]
  RESET --> SHOW
  SHOW --> REVEAL["Reveal next move: revealNext clamps at total steps"]
  REVEAL -->|"1 or more moves shown"| OVER
  REVEAL --> DONE{"all 3 moves shown?"}
  DONE -->|no| SHOW
  DONE -->|yes| COMPLETE["button disabled, status: proof complete, focus moves to Start over"]
  COMPLETE --> OVER["Start the sheet over: revealed = 0, focus back to Reveal"]
  OVER --> SHOW
  PAGE -.->|"runtime error, only if NEXT_PUBLIC_SENTRY_DSN set"| SENTRY["Sentry, errors only, scrubEvent strips request, user, query strings"]
  DIRECT["separate request: GET /more-projects (old URL)"] --> REDIR["308 to bookchaowalit.com"]
```

Sources: `app/page.tsx`, `components/workshop-view.tsx`, `lib/math-workshop.ts`, `lib/sentry.ts`, `instrumentation.ts`, `instrumentation-client.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: สถานะทั้งหมดอยู่ใน React state (รีโหลดแล้วกลับไปโจทย์แรก, 0 ขั้น); ไม่มี fetch ไปที่ใดนอกจาก Sentry; `app/robots.ts` และ `app/sitemap.ts` ชี้หน้าเดียว. PRODUCT.md ระบุว่า Vercel project เชื่อม Git กับ `main` และ push ถึง deploy [ต้องยืนยัน] สถานะ deploy ปัจจุบัน (PRODUCT.md บันทึกเมื่อ 2026-10-23 ว่า push L2 ของวันนั้นอาจไม่ได้ deploy เพราะชนเพดานรายวัน ส่วนแพตช์ CVE ของวันเดียวกัน deploy สำเร็จ; ไม่ยืนยันว่า production รัน commit ไหน). ปุ่ม More projects ใน footer ลิงก์ตรงไป bookchaowalit.com ไม่ผ่าน `/more-projects`.

## To-Be

ไม่มี To-Be ที่เขียนไว้

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ของผลิตภัณฑ์ (โจทย์คงที่ 3 ข้อ ไม่มีแบบฝึก/ให้คะแนน ตามที่ PRODUCT.md ระบุว่า "ไม่ทำ") → owner กำหนดว่าจะคงเป็น demo หรือขยาย | decide | owner | `PRODUCT.md` §What does not work; ไม่มี spec ใน repo |

## Open questions

- production รัน commit ล่าสุดของ `main` แล้วหรือยัง (PRODUCT.md บันทึก deploy ที่อาจค้างจาก quota เมื่อ 2026-10-23)
