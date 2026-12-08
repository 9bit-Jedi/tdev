---
name: u:utility-query
description: "Write a short, safe production shell_plus query. Use when the user asks for a shell_plus or Django ORM query, a count, or a data pull."
---

Short production shell_plus query. Read models first, real fields only. Caution on large tables (User, Classroom, BillingProfile, their one-to-one tables): indexed filters, date bounds, values_list, slice, count() first, no broad select_related. Read-only. No model imports (shell_plus auto-loads them). Clean output.
