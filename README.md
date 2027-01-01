# TekyPro, a case study in one route that carries no auth

**A certificate nobody can check is just a picture.**

The learning platform behind a US tech institute. Courses, live sessions with
attendance, assessments, payments, and the credential a learner walks away with.
Sixty-one data models, built and maintained by me alone across two years, still
shipping.

The production code is private and owned by the client. This repository is the
reasoning. The platform is live at tekypro.com.

---

## The problem nobody was solving

Every learning platform I looked at put certificate verification behind a login.

Think about who that locks out. The learner has an account, and the learner
already knows the certificate is real. **The one person who needs to check it is
an employer in another country who will never sign up for a learning platform to
check one candidate.**

So the credential was being issued to the learner and proved to nobody. A PDF
arrives in an inbox and there is no way to tell a real one from a screenshot
somebody edited.

---

## The decision

**One route in the entire certificate module carries no auth middleware, on purpose.**

```
GET  /certificates/my          authenticate     your certificates
GET  /certificates/download    authenticate     your PDF
GET  /verify/:publicId         none             anyone, no account
```

Listing your certificates needs a session. Downloading one needs a session.
**Verifying one does not.**

The certificate carries its own public ID. Anyone holding the link opens it and
gets back who earned it, which track, and how long it ran.

**Sixty-one models sit behind this platform and exactly one of them was designed
to be read by a stranger.**

---

## What it cost, because it was not free

A public endpoint is a public surface.

How much to reveal about a real person, how hard the IDs are to guess, and what
stops somebody walking the whole range are live questions, not solved ones. They
have to be revisited as the platform grows rather than settled once and forgotten.

I am writing that here rather than leaving it out, because a case study that only
lists upsides is a brochure.

---

## Why this was a business decision wearing technical clothes

An institute sells a credential. A credential is worth exactly what a stranger
can confirm without asking permission.

Put verification behind a login and the certificate is a souvenir. Make it a link
an employer can open in five seconds and the certificate becomes a reason to pay
for the course.

**Same database. Same PDF. One missing line of middleware, and the product is
worth more.**

---

## Scale and role

Sole engineer, full-stack, 2025 to 2026 and ongoing. Sixty-one data models
covering courses, cohorts, live sessions, attendance, assessments, grading,
payments, certificates and the admin surface over all of it.

## Stack

Node and Express with PostgreSQL and Sequelize. Redis for caching and sessions.
Socket.IO for live sessions. React with React Query on the front. Stripe for
payments, Cloudinary for media, Docker for deployment.

---

## If you only read one thing

**A credential is only worth what a stranger can check without asking permission.**

---

Anointed Excel. Full-stack engineer, Lagos, working globally.
anointedexcel.netlify.app
