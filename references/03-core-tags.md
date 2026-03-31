# JSTL Core Tags — Complete Reference

The core tag library (`c:`) provides flow control, variable management, and safe output. It's the most commonly used JSTL library.

```jsp
<%@ taglib prefix="c" uri="jakarta.tags.core" %>
```

## Tags We Already Use

### `<c:forEach>` — Iteration

Loops over collections (ArrayList, arrays, etc.):

```jsp
<c:forEach var="topic" items="${topics}" varStatus="status">
  <li>${status.count}. ${topic.name}</li>
</c:forEach>
```

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `var` | Loop variable name | `var="topic"` |
| `items` | Collection to iterate | `items="${topics}"` |
| `varStatus` | Loop metadata | `varStatus="status"` |

**varStatus properties:**
- `${status.index}` — zero-based position (0, 1, 2...)
- `${status.count}` — one-based position (1, 2, 3...)
- `${status.first}` — true for the first item
- `${status.last}` — true for the last item

### `<c:if>` — Single Condition

Renders content only when the condition is true. **No else branch.**

```jsp
<c:if test="${not empty error}">
  <p style="color: red;">${error}</p>
</c:if>

<c:if test="${not empty topic}">
  <input type="hidden" name="topicid" value="${topic.id}" />
</c:if>
```

**When to use:** Simple yes/no checks where you don't need an else.

---

## Tags New This Week

### `<c:out>` — XSS-Safe Output

Outputs a value with HTML escaping. This prevents Cross-Site Scripting (XSS) attacks.

```jsp
<%-- UNSAFE — raw output, vulnerable to XSS --%>
${topic.name}

<%-- SAFE — HTML-escaped output --%>
<c:out value="${topic.name}" />
```

**What it escapes:**

| Character | Escaped To | Why |
|-----------|-----------|-----|
| `<` | `&lt;` | Prevents HTML tag injection |
| `>` | `&gt;` | Prevents HTML tag injection |
| `&` | `&amp;` | Prevents entity injection |
| `"` | `&quot;` | Prevents attribute breakout |
| `'` | `&#039;` | Prevents attribute breakout |

**XSS attack example:**

If a user creates a topic named `<script>alert('hacked')</script>`:

- `${topic.name}` → Browser executes the script (attack succeeds!)
- `<c:out value="${topic.name}" />` → Browser displays `<script>alert('hacked')</script>` as text (safe)

**The `default` attribute:**

```jsp
<%-- If topic.name is null, outputs "Unnamed" --%>
<c:out value="${topic.name}" default="Unnamed" />

<%-- Useful in form inputs — outputs empty string if null --%>
<input value="<c:out value='${topic.name}' default='' />" />
```

**Rule:** Always use `<c:out>` for user-provided data (names, titles, descriptions). System values (IDs, paths, counts) are safe with raw `${...}`.

### `<c:choose>/<c:when>/<c:otherwise>` — Multi-Branch Conditional

Works like Java's `if/else-if/else`. Only ONE branch executes.

```jsp
<c:choose>
  <c:when test="${not empty error}">
    <p style="color: red;"><c:out value="${error}" /></p>
  </c:when>
  <c:when test="${not empty success}">
    <p style="color: green;"><c:out value="${success}" /></p>
  </c:when>
  <c:otherwise>
    <p>Ready to add a topic.</p>
  </c:otherwise>
</c:choose>
```

**Structure:**
- `<c:choose>` — wrapper (like `switch` or `if/else-if` block)
- `<c:when test="...">` — each condition (like `case` or `else if`)
- `<c:otherwise>` — default fallback (like `default` or `else`) — optional

**vs `<c:if>`:**

| | `<c:if>` | `<c:choose>` |
|---|---|---|
| Branches | 1 (no else) | Multiple |
| Mutual exclusion | No — all `<c:if>` blocks checked independently | Yes — only first matching `<c:when>` runs |
| Java equivalent | `if (condition) { }` | `if/else-if/else` |
| Use when | Simple presence check | Multiple exclusive states |

**Why `<c:choose>` matters:** With two `<c:if>` blocks, both could render if both conditions are true. With `<c:choose>`, only the first match renders — it's mutually exclusive.

### `<c:set>` — Store Variables

Sets a variable in the specified scope (defaults to page scope):

```jsp
<%-- Store a value for reuse --%>
<c:set var="topicCount" value="${topics.size()}" />
<p>You have ${topicCount} topics</p>

<%-- Store a computed value --%>
<c:set var="isEditMode" value="${not empty topic}" />

<%-- Store in a specific scope --%>
<c:set var="user" value="Sandip" scope="session" />
```

**When to use:** When you need to reuse a computed value multiple times, or to make expressions cleaner.

**Scope options:** `page` (default), `request`, `session`, `application`.

## Summary — Which Tag to Use When

| Situation | Tag |
|-----------|-----|
| Loop over a list | `<c:forEach>` |
| Simple yes/no condition | `<c:if>` |
| Multiple exclusive conditions | `<c:choose>/<c:when>` |
| Display user input safely | `<c:out>` |
| Store a reusable value | `<c:set>` |
