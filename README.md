# Learning Logs — Week 6 Advanced JSTL Tutorial

## Enhancing Topic Pages with Formatting, XSS Protection, and Error Pages

> **Your app works — topics and entries CRUD, login, registration.** Now make it better: format dates nicely, protect against XSS attacks, and handle errors gracefully.

---

## Why This Week Matters

In Weeks 4-5, you built a working web app with JSTL Core (`<c:forEach>`, `<c:if>`, EL expressions). But there are gaps:

| What's Missing | The Problem |
|---------------|-------------|
| Raw timestamps displayed | Users see "2026-03-24 10:30:15.0" — ugly and confusing |
| No XSS protection | Topic names with `<script>` tags would execute in the browser |
| No `else` branch | `<c:if>` can't do if/else — you need separate blocks for each condition |
| No collection counts | Users can't see how many topics they have at a glance |
| Default 404 page | Tomcat's error page exposes server details and looks unprofessional |

This week introduces **advanced JSTL features** to fix all of these:

| Feature | What It Does | Replaces |
|---------|-------------|----------|
| `<fmt:formatDate>` | Formats timestamps to "Mar 24, 2026" | Raw `${topic.createdAt}` |
| `<c:out>` | Escapes HTML in user input (XSS protection) | Raw `${topic.name}` |
| `<c:choose>/<c:when>` | Multi-branch if/else-if/else | Multiple `<c:if>` blocks |
| `${topics.size()}` | Shows collection count | Nothing (not displayed) |
| Custom error page | Professional 404 page with navigation back | Tomcat default 404 |

---

## What's Already Done

**Everything** from Weeks 4-5 is provided complete — no changes needed:

| Category | Files | Status |
|----------|-------|--------|
| Entities | `Topic.java` (with userId), `Entry.java`, `User.java` | Provided |
| DAOs | `TopicDao`/`TopicDaoImpl`, `EntryDao`/`EntryDaoImpl`, `UserDao`/`UserDaoImpl` | Provided |
| Servlets | `TopicServlet`, `EntryServlet`, `RegisterServlet`, `LoginServlet` | Provided |
| JSPs | `entry-list.jsp`, `entry-add-edit.jsp`, `register.jsp`, `login.jsp` | Provided |
| Utils | `DatabaseConnection`, `ValidationUtil`, `PasswordUtil` | Provided |
| CSS | `main.css`, `topic-list.css`, `topic-add.css`, `entry-list.css`, `entry-add.css`, `auth.css` | Provided |
| SQL | `learninglog.sql`, `seed.sql` | Provided |

> **No Java changes this week.** All TODOs are in JSP files and web.xml — you're enhancing the **View** layer.

---

## What You'll Build

8 TODOs across 4 files:

| # | File | What You'll Build |
|---|------|-------------------|
| 1 | `topic-list.jsp` | Add `fmt` taglib directive |
| 2 | `topic-list.jsp` | Format topic dates with `<fmt:formatDate>` |
| 3 | `topic-list.jsp` | Display topic count using `${topics.size()}` |
| 4 | `topic-list.jsp` | Use `<c:out>` for XSS-safe topic names |
| 5 | `topic-add-edit.jsp` | Use `<c:choose>/<c:when>` for error/success display |
| 6 | `topic-add-edit.jsp` | Use `<c:out>` for pre-filled form values |
| 7 | `error404.jsp` | Create custom styled 404 error page |
| 8 | `web.xml` | Add `<error-page>` config to map 404 to custom page |

---

## Architecture

### What Changes This Week

```
Week 6 enhances the VIEW layer only — no servlet or DAO changes:

Browser → TopicServlet (unchanged) → topic-list.jsp (ENHANCED)
                                   → topic-add-edit.jsp (ENHANCED)

Browser → /nonexistent-url → web.xml error-page config → error404.jsp (NEW)
```

### JSTL Tag Libraries Used

```mermaid
graph LR
    A[JSTL 3.0] --> B["Core (c:)"]
    A --> C["Formatting (fmt:)"]
    B --> D["c:forEach — loops"]
    B --> E["c:if — single condition"]
    B --> F["c:choose — multi-branch"]
    B --> G["c:out — XSS-safe output"]
    B --> H["c:set — store variables"]
    C --> I["fmt:formatDate — date formatting"]
    style F fill:#e8f5e9
    style G fill:#e8f5e9
    style I fill:#e8f5e9
```

Green = **new this week**. The rest you already know from Week 4.

### `<c:out>` vs `${...}` — XSS Protection

```
User creates topic named: <script>alert('hacked')</script>

With ${topic.name}:
  Browser receives: <script>alert('hacked')</script>
  Result: Script EXECUTES — attacker's code runs on your page!

With <c:out value="${topic.name}" />:
  Browser receives: &lt;script&gt;alert('hacked')&lt;/script&gt;
  Result: Displays as TEXT — safe, no execution
```

---

## Project Structure

```
learning-logs-web-jsp-jstl-tutorial/
├── pom.xml                                    WAR packaging + Jakarta EE deps
├── sql/
│   ├── learninglog.sql                        Database schema (users + topics + entries)
│   └── seed.sql                               Sample data (testuser with BCrypt hash)
├── references/                                EL, JSTL, and error page guides
├── src/main/
│   ├── java/com/learninglogs/
│   │   ├── controller/
│   │   │   ├── TopicServlet.java              Provided
│   │   │   ├── EntryServlet.java              Provided
│   │   │   ├── RegisterServlet.java           Provided
│   │   │   └── LoginServlet.java              Provided
│   │   ├── entity/
│   │   │   ├── Topic.java                     Provided
│   │   │   ├── Entry.java                     Provided
│   │   │   └── User.java                      Provided
│   │   ├── dao/
│   │   │   ├── TopicDao.java                  Provided
│   │   │   ├── TopicDaoImpl.java              Provided
│   │   │   ├── EntryDao.java                  Provided
│   │   │   ├── EntryDaoImpl.java              Provided
│   │   │   ├── UserDao.java                   Provided
│   │   │   └── UserDaoImpl.java               Provided
│   │   └── utils/
│   │       ├── DatabaseConnection.java        Provided
│   │       ├── ValidationUtil.java            Provided
│   │       └── PasswordUtil.java              Provided
│   └── webapp/
│       ├── error404.jsp                       ★ TODO 7 — custom 404 page
│       ├── static/
│       │   ├── css/
│       │   │   ├── main.css                   Provided
│       │   │   ├── topic-list.css             Provided (+ .date style)
│       │   │   ├── topic-add.css              Provided
│       │   │   ├── entry-list.css             Provided
│       │   │   ├── entry-add.css              Provided
│       │   │   ├── auth.css                   Provided
│       │   │   └── error.css                  Provided (error page styles)
│       │   ├── images/book.png                Provided
│       │   └── js/                            Empty (future use)
│       └── WEB-INF/
│           ├── views/
│           │   ├── topic-list.jsp             ★ TODOs 1-4
│           │   ├── topic-add-edit.jsp         ★ TODOs 5-6
│           │   ├── entry-list.jsp             Provided
│           │   ├── entry-add-edit.jsp         Provided
│           │   ├── register.jsp               Provided
│           │   └── login.jsp                  Provided
│           └── web.xml                        ★ TODO 8
```

---

## TODO List

### Topic List Page (`WEB-INF/views/topic-list.jsp`)

| # | Title | What You Build |
|---|-------|---------------|
| 1 | Add fmt Taglib Directive | `<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>` |
| 2 | Format Topic Dates | `<fmt:formatDate value="${topic.createdAt}" pattern="MMM d, yyyy" />` |
| 3 | Display Topic Count | `${topics.size()}` in the navbar title |
| 4 | XSS-Safe Topic Names | `<c:out value="${topic.name}" />` replacing raw `${topic.name}` |

### Add/Edit Topic Page (`WEB-INF/views/topic-add-edit.jsp`)

| # | Title | What You Build |
|---|-------|---------------|
| 5 | Error/Success with c:choose | `<c:choose>/<c:when>` replacing `<c:if>` for multi-branch display |
| 6 | XSS-Safe Form Values | `<c:out value='${topic.name}' default='' />` in input value attribute |

### Error Page + Config

| # | Title | What You Build |
|---|-------|---------------|
| 7 | Custom 404 Page | `error404.jsp` — page with error.css and "Go to Topics" link |
| 8 | Error Page Config | `<error-page>` block in web.xml mapping 404 to `/error404.jsp` |

---

## Key Concepts

### `<c:out>` vs `${...}` — When to Use Each

| | `${expression}` | `<c:out value="${expression}" />` |
|---|---|---|
| **Output** | Raw — no escaping | HTML-escaped |
| **XSS Safe?** | No | Yes |
| **Use for** | Non-user data (context paths, IDs) | **All user-provided data** |
| **What it escapes** | Nothing | `< > & " '` |

**Rule of thumb:** If the data came from a user (topic names, entry titles, form inputs), use `<c:out>`. If it's system-generated (IDs, paths, counts), `${...}` is fine.

### `<fmt:formatDate>` — Date Formatting

Converts `java.sql.Timestamp` to readable strings using pattern symbols:

| Symbol | Meaning | Example |
|--------|---------|---------|
| `MMM` | Abbreviated month | Jan, Feb, Mar |
| `MMMM` | Full month name | January, February |
| `d` | Day of month | 1, 15, 31 |
| `dd` | Day (zero-padded) | 01, 15, 31 |
| `yyyy` | 4-digit year | 2026 |
| `EEEE` | Day of week | Monday, Tuesday |

Common patterns:
```
"MMM d, yyyy"    → "Mar 24, 2026"
"dd/MM/yyyy"     → "24/03/2026"
"EEEE, MMMM d"  → "Monday, March 24"
```

### `<c:choose>` vs `<c:if>` — When to Use Each

| | `<c:if>` | `<c:choose>/<c:when>` |
|---|---|---|
| **Branches** | Single condition, no else | Multiple branches, only one executes |
| **Java equivalent** | `if (condition) { }` | `if/else-if/else` |
| **Use when** | One simple check | Multiple exclusive conditions |

```jsp
<%-- c:if — one condition, no else --%>
<c:if test="${not empty error}">
  <p>${error}</p>
</c:if>

<%-- c:choose — error OR success OR nothing --%>
<c:choose>
  <c:when test="${not empty error}">
    <p style="color: red;">${error}</p>
  </c:when>
  <c:when test="${not empty success}">
    <p style="color: green;">${success}</p>
  </c:when>
</c:choose>
```

> **Note:** The current `TopicServlet` redirects after a successful add/edit — so the success branch doesn't trigger yet. We include it for two reasons: (1) it demonstrates multi-branch `<c:choose>` properly (one branch would just be a verbose `<c:if>`), and (2) Week 7+ may add flash messages or change to forward instead of redirect, making this branch active.

### `<c:set>` — Storing Variables

Store intermediate values for reuse:

```jsp
<c:set var="topicCount" value="${topics.size()}" />
<p>You have ${topicCount} topics</p>
```

Useful when you need the same computed value multiple times — avoids calling `.size()` repeatedly.

### Custom Error Pages — Why They Matter

| | Default Tomcat 404 | Custom error404.jsp |
|---|---|---|
| **Appearance** | Raw HTML, Tomcat branding | Matches your app's design |
| **Security** | Exposes server version (Tomcat 10.x) | No server details leaked |
| **User experience** | Dead end — no navigation | "Go to Topics" link to get back |
| **Professionalism** | Looks like a broken site | Looks intentional and polished |

### JSTL `fmt` Taglib URI — Jakarta vs Java EE

```jsp
<%-- CORRECT (Jakarta EE — what we use) --%>
<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>

<%-- WRONG (old Java EE — lecturer's slides may show this) --%>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>
```

Our project uses **Jakarta EE** (Tomcat 10+, JSTL 3.0). The old `java.sun.com` URIs are for Java EE (Tomcat 9 and earlier). Using the wrong URI causes a runtime error — the taglib won't be found.

---

## Database Setup

> **Note:** If you already have the `learning_logs` database from Week 5, no changes needed — the schema is the same.

1. Start **MySQL** in XAMPP
2. Open **phpMyAdmin** (`http://localhost/phpmyadmin`)
3. Click the `learning_logs` database (or create it if it doesn't exist)
4. **Import** tab → Choose `sql/learninglog.sql` → Import
5. **Import** tab → Choose `sql/seed.sql` → Import

The seed data includes a test user:
- **Username:** `testuser`
- **Password:** `Test@123`

---

## Getting Started

### Prerequisites

- **XAMPP** running (MySQL only — for the database)
- **IntelliJ IDEA Ultimate**
- **Java 25** installed

### Step 1: Setup Database

Follow the [Database Setup](#database-setup) instructions above (skip if already done from Week 5).

### Step 2: Study the Existing Code

Before writing code, look at the current topic pages to understand what you're enhancing:

- **`topic-list.jsp`** — Currently uses `${topic.name}` (raw) and doesn't show dates
- **`topic-add-edit.jsp`** — Currently uses `<c:if>` (no else branch) and raw EL for form values
- **`web.xml`** — Currently only has welcome-file config (no error handling)

### Step 3: Complete the TODOs

Work through the TODOs in order:

1. **TODOs 1-4** — `topic-list.jsp`: Add fmt taglib, format dates, show count, escape names
2. **TODOs 5-6** — `topic-add-edit.jsp`: Use c:choose for messages, c:out for form values
3. **TODO 7** — `error404.jsp`: Create the custom 404 page
4. **TODO 8** — `web.xml`: Add error-page config

### Step 4: Build and Run

Compile first to check for errors:
```
mvn clean compile
```

Then build and run:
```
mvn clean package cargo:run
```

- First run downloads Tomcat automatically (~30 seconds)
- Wait for: `Tomcat 10.x Embedded is started`
- Visit `http://localhost:9090/learning-logs/topic`
- Press `Ctrl+C` to stop the server

> **Port note:** The default port is **9090** (not 8080) to avoid conflicts with other apps. If 9090 is also in use, override it:
> ```
> mvn clean package cargo:run -Dcargo.servlet.port=9191
> ```

---

## Test Cases

| # | Test | Expected Result |
|---|------|----------------|
| 1 | Topic list shows formatted dates | "Mar 24, 2026" format (not raw timestamp) |
| 2 | Topic list shows count in navbar | "Topic Lists (5)" or similar |
| 3 | Create topic with `<script>alert('xss')</script>` as name | Stored in DB, displayed as escaped text (not executed) |
| 4 | Edit topic — form shows pre-filled name escaped | No XSS in form input value |
| 5 | Click the XSS topic to view its entries | **Alert popup appears!** (see note below) |
| 6 | Submit invalid topic (empty name) | Red error message displayed via c:choose |
| 7 | Visit `/learning-logs/nonexistent` | Custom 404 page (not Tomcat default) |
| 8 | Click "Go to Topics" on 404 page | Navigates to topic list |
| 9 | All existing topic CRUD still works | Add, edit, delete, search — unaffected |
| 10 | All existing entry CRUD still works | Add, edit, delete, search — unaffected |
| 11 | Login and register still work | Unaffected by view-layer changes |

> **Test 5 — Why does the XSS attack work on the entry page?**
>
> The topic list page is safe because you added `<c:out>` (TODO 4). But the entry list page (`entry-list.jsp`) still uses raw `${topic.name}` to display the topic title. When you click the XSS topic, the entry page renders `<script>alert('xss')</script>` as **actual HTML** — and the browser executes it.
>
> This is a powerful demonstration of why `<c:out>` matters: **the same data is safe on one page and dangerous on another**, depending on how it's output. You fixed the topic pages in this tutorial — you'll fix the entry pages in the **Workshop**.

---

## Progress Tracker

### Topic List Page
- [ ] **TODO 1** — topic-list.jsp: Add `<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>`
- [ ] **TODO 2** — topic-list.jsp: Format `createdAt` with `<fmt:formatDate pattern="MMM d, yyyy" />`
- [ ] **TODO 3** — topic-list.jsp: Show topic count with `${topics.size()}`
- [ ] **TODO 4** — topic-list.jsp: Use `<c:out value="${topic.name}" />` for XSS safety

### Add/Edit Topic Page
- [ ] **TODO 5** — topic-add-edit.jsp: Replace `<c:if>` with `<c:choose>/<c:when>` for error/success
- [ ] **TODO 6** — topic-add-edit.jsp: Use `<c:out>` with `default` attribute in form input value

### Error Handling
- [ ] **TODO 7** — error404.jsp: Create custom 404 page linking error.css with "Go to Topics" link
- [ ] **TODO 8** — web.xml: Add `<error-page>` mapping 404 to `/error404.jsp`

### Final Checks
- [ ] `mvn clean compile` builds without errors
- [ ] `mvn clean package cargo:run` starts Tomcat successfully
- [ ] Topic list shows formatted dates (not raw timestamps)
- [ ] Topic list shows topic count in navbar
- [ ] XSS attempt in topic name is escaped (displayed as text, not executed)
- [ ] Edit topic form pre-fills value safely with `<c:out>`
- [ ] c:choose shows error OR success (not both)
- [ ] Custom 404 page appears for non-existent URLs
- [ ] 404 page has "Go to Topics" link that works
- [ ] All existing CRUD, login, and register features still work

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `The absolute uri: [jakarta.tags.fmt] cannot be resolved` | Wrong taglib URI or missing dependency | Use `uri="jakarta.tags.fmt"` (not `java.sun.com`). Check pom.xml has JSTL 3.0 deps |
| `fmt:formatDate` shows nothing | `createdAt` is null | Check that topics in the database have `created_at` timestamps |
| Date format looks wrong | Wrong pattern symbols | `MMM` = abbreviated month, `d` = day, `yyyy` = year. Check case sensitivity |
| `<c:out>` shows literal `<c:out .../>` text | Missing core taglib directive | Add `<%@ taglib prefix="c" uri="jakarta.tags.core" %>` at top of JSP |
| 404 page not showing (still Tomcat default) | web.xml config missing or wrong path | Check `<location>/error404.jsp</location>` — must start with `/` |
| 404 page shows but "Go to Topics" link broken | Missing contextPath | Use `href="${pageContext.request.contextPath}/topic"` |
| Topic name with quotes breaks form | Raw EL in value attribute | Use `<c:out value='${topic.name}' default='' />` inside value="..." |
| c:choose shows nothing | Both error and success are empty | That's correct — nothing to show. Test by submitting an empty topic name |

---

*Informatics College Pokhara — Java Programming By Sandesh Hamal*
