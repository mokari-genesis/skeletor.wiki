CLEAN CODE PRINCIPLES

These guidelines exist to keep Nilo code easy to read, easy to review, and easy to change.
They are guidelines, not dogma. Use judgment and optimize for the next developer reading the code.


1. Readability over cleverness
   Prefer code that is obvious at first glance. Avoid “smart” one-liners when they reduce clarity.

Good:
`if (!user.isActive) return;`
`sendWelcomeEmail(user);`

Avoid:
`user.isActive && sendWelcomeEmail(user);`

Good:
`const isEligible = age >= 18 && hasConsent;`
`if (!isEligible) return;`

Avoid:
return age >= 18 && hasConsent ? doThing() : null;

---

2. One responsibility per function
   A function should do one thing. If it needs “and then…” more than once, split it.

Good:
`async function createPatient(input) {`
`const validated = validatePatient(input);`
`const patient = await patientRepo.insert(validated);`
`await audit.log("patient.created", { patientId: patient.id });`
`return patient;`
`}`

Avoid:
`async function createPatient(input) {`
`// validate`
`// transform`
`// insert`
`// send email`
`// write audit`
`// schedule job`
`// update cache`
`// etc...`
`}`

Good (split responsibilities):
`async function createPatient(input) {`
`const validated = validatePatient(input);`
`const patient = await patientRepo.insert(validated);`
`await recordPatientCreated(patient.id);`
`return patient;`
`}`

`async function recordPatientCreated(patientId) {`
`await audit.log("patient.created", { patientId });`
`}`

---

3. Keep functions small and focused
   Aim for 20–40 lines per function (soft limit). If it requires scrolling, extract helpers.

Good:
`function formatFullName(p) {`
`return `${p.firstName} ${p.lastName}`.trim();`
`}`

Avoid:
`function formatFullName(p) {`
`// many branches, formatting, fallbacks, cleanup, extra logic...`
`}`

---

4. Name things like they matter
   Names should explain intent, not implementation. Avoid abbreviations or generic names.

Good:
const appointmentStart = parseIso(input.startsAt);
const isOverlapping = isAppointmentOverlapping(existing, appointmentStart, appointmentEnd);

Avoid:
`const s = parseIso(input.startsAt);`
`const ok = chk(existing, s, e);`

Rule of thumb:
If you need a comment to explain a name, rename it.

5. Avoid deep nesting
   Prefer early returns and guard clauses. Keep nesting to 2–3 levels max.

Good:
`function canAccessPatient(user, patient) {`
`if (!user.isActive) return false;`
`if (!user.roles.includes("DOCTOR")) return false;`
`return user.companyId === patient.companyId;`
`}`

Avoid:
`function canAccessPatient(user, patient) {`
`if (user.isActive) {`
`if (user.roles.includes("DOCTOR")) {`
`if (user.companyId === patient.companyId) {`
`return true;`
`}`
`}`
`}`
`return false;`
`}`

Good (guard clause pattern):
`function updateAppointmentStatus(appt, nextStatus) {`
`if (!appt) throw new Error("Appointment not found");`
`if (!isValidTransition(appt.status, nextStatus)) {`
`throw new Error("Invalid status transition");`
`}`
`appt.status = nextStatus;`
`}`

6. Don’t repeat yourself (but don’t over-abstract)
   Duplicate logic multiplies bugs. Extract shared logic when repetition appears.
   Avoid introducing abstractions too early.

Good (extract repeated validation):
`function assertSameCompany(userCompanyId, entityCompanyId) {`
`if (userCompanyId !== entityCompanyId) {`
`throw new Error("Forbidden: cross-company access");`
`}`
`}`

`function getPatient(user, patient) {`
`assertSameCompany(user.companyId, patient.companyId);`
`return patient;`
`}`

Avoid (repeat same checks everywhere):
`function getPatient(user, patient) {`
`if (user.companyId !== patient.companyId) throw new Error("Forbidden");`
`return patient;`
`}`

`function getAppointment(user, appt) {`
`if (user.companyId !== appt.companyId) throw new Error("Forbidden");`
`return appt;`
`}`

Rule of thumb:
Abstract at 3+ repetitions or when reuse is clearly intended.


7. Explicit beats implicit
   Avoid “magic” behavior and hidden dependencies. Make inputs/outputs explicit.

Good:
`function toUtcIso(date, timezone) {`
`return convertToUtcIso(date, timezone);`
`}`

Avoid:
`function toUtcIso(date) {`
`// relies on machine timezone and implicit parsing`
`return new Date(date).toISOString();`
`}`

Good (explicit dependency injection):
`function createApiClient({ baseUrl, getToken }) {`
`return async function request(path, options) {`
`const token = await getToken();`
`return fetch(`${baseUrl}${path}`, {`
`...options,`
`headers: { ...options.headers, Authorization: `Bearer ${token}` }`
`});`
`};`
`}`

Avoid (global token access hidden):
`async function request(path, options) {`
`return fetch(API_URL + path, {`
`...options,`
`headers: { Authorization: `Bearer ${globalToken}` }`
`});`
`}`


8. Validate at the boundaries
   Validate inputs where they enter the system.
   Frontend: validate forms before submit.
   Backend: validate request payloads before business logic.
   DB: constraints for integrity.

Good (backend schema validation):
`const input = CreateAppointmentSchema.parse(req.body);`
`return appointmentService.create(input);`

Avoid:
`// trust req.body shape and pass it through`
`return appointmentService.create(req.body);`

Good (frontend form):
`const form = useForm({ resolver: zodResolver(schema) });`
`// show errors before submit`


9. Keep side effects contained
   Side effects include DB writes, network calls, logging, queues.
   Prefer pure functions for compute; isolate IO in services/repositories.

Good (pure compute separated):
`function calculateEndTime(startsAt, durationMinutes) {`
`return addMinutes(startsAt, durationMinutes);`
`}`

`async function createAppointment(input) {`
`const endsAt = calculateEndTime(input.startsAt, input.durationMinutes);`
`return appointmentRepo.insert({ ...input, endsAt });`
`}`

Avoid (mix compute + IO + logging everywhere):
`async function createAppointment(input) {`
`const endsAt = addMinutes(input.startsAt, input.durationMinutes);`
`console.log("creating appointment", input); // also logs sensitive fields`
`return db.insert("appointments", { ...input, endsAt });`
`}`

10. Error handling should be predictable
    Use explicit, typed errors with clear codes.
    Don’t leak internal details to clients.
    Log enough context to debug, but never log sensitive data.

Good:
`throw new DomainError(`
`"APPOINTMENT_OVERLAP",`
`"Appointment overlaps an existing booking"`
`);`

Avoid:
`throw new Error("bad");`

Good (safe API error response):
`return res.status(409).json({`
`code: "APPOINTMENT_OVERLAP",`
`message: "Appointment overlaps an existing booking",`
`requestId`
`});`

Avoid (leaking internals):
`return res.status(500).json({ error: err.stack });`


11. Comments explain why, not what
    Comments should explain intent, constraints, or business rules.
    Avoid comments that restate obvious code.

Good:
// Store timestamps in UTC to avoid DST issues across clinics.
`const createdAt = new Date().toISOString();`

Avoid:
// set status to confirmed
`appointment.status = "confirmed";`

Good:
// We keep this check server-side even if the UI hides the button.
`if (!user.roles.includes("ADMIN")) throw new Error("Forbidden");`

12. Make code review easy
    Before opening a PR:

* Remove dead/commented code
* Keep diffs small and focused
* Add tests for critical logic
* Prefer multiple small PRs over one large PR

Good (small PR strategy):
PR 1: DB migration + repository functions
PR 2: API handler + tests
PR 3: UI page + integration wiring

Avoid:
One PR that changes DB + API + UI + refactors unrelated code

Quick checklist before committing code:

* Functions are small and focused
* Names are intention-revealing
* No deep nesting
* No duplicated logic
* Validation exists at system boundaries
* Errors are explicit and safe
* No sensitive data is logged
