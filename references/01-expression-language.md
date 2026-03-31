# Expression Language (EL) in JSP

## What Is EL?

Expression Language is a compact syntax designed to simplify accessing data in JSP pages. It eliminates the need for Java scriptlet tags (`<% %>`) and makes JSP pages more readable for frontend developers.

**Syntax:** `${expression}`

```jsp
<%-- Old way (scriptlet) — hard to read, mixes Java and HTML --%>
<%= ((User) request.getAttribute("user")).getName() %>

<%-- EL way — clean and simple --%>
${user.name}
```

## Key Features

### 1. Auto Null Handling

EL gracefully handles `null` values — it outputs an empty string instead of throwing a `NullPointerException`.

```jsp
${user}        <%-- If user is null, outputs nothing (no error) --%>
${user.name}   <%-- If user is null, outputs nothing (no NPE) --%>
```

In Java scriptlets, `user.getName()` would throw an NPE if `user` is null. EL is safer by default.

### 2. Scope Searching

When you write `${user}`, EL automatically searches through four scopes in order:

| Order | Scope | How It's Set |
|-------|-------|-------------|
| 1 | **Page** | `pageContext.setAttribute("user", ...)` |
| 2 | **Request** | `request.setAttribute("user", ...)` |
| 3 | **Session** | `session.setAttribute("user", ...)` |
| 4 | **Application** | `application.setAttribute("user", ...)` |

EL finds the first match and stops. This is why `request.setAttribute("topics", topicList)` in a servlet makes `${topics}` work in the JSP — EL finds it in request scope.

### 3. Explicit Scope Mapping

You can target a specific scope directly:

```jsp
${requestScope.user}        <%-- Only look in request scope --%>
${sessionScope.username}    <%-- Only look in session scope --%>
${applicationScope.count}   <%-- Only look in application scope --%>
```

This is useful when the same name might exist in multiple scopes.

### 4. Implicit Objects

EL provides built-in objects for common tasks:

| Object | What It Accesses | Example |
|--------|-----------------|---------|
| `param` | URL/form parameters | `${param.topicid}` for `?topicid=5` |
| `paramValues` | Multi-value parameters | `${paramValues.colors}` |
| `pageContext` | Page context info | `${pageContext.request.contextPath}` |
| `requestScope` | Request attributes | `${requestScope.error}` |
| `sessionScope` | Session attributes | `${sessionScope.userId}` |

### 5. Property Access

EL uses the dot (`.`) operator to call getter methods automatically:

```jsp
${topic.name}       <%-- Calls topic.getName() --%>
${topic.createdAt}  <%-- Calls topic.getCreatedAt() --%>
${entry.id}         <%-- Calls entry.getId() --%>
```

The property name maps to a getter: `name` → `getName()`, `createdAt` → `getCreatedAt()`.

### 6. Method Calls

EL can call methods directly (since EL 3.0):

```jsp
${topics.size()}    <%-- Calls ArrayList.size() — returns the count --%>
${name.length()}    <%-- Calls String.length() --%>
```

### 7. Operators

EL supports comparison, arithmetic, and logical operators:

```jsp
<%-- Comparison --%>
${topic.id == 1}           <%-- equals --%>
${user != null}            <%-- not equals --%>

<%-- Empty check --%>
${empty topics}            <%-- true if null, empty string, or empty collection --%>
${not empty error}         <%-- true if error has a value --%>

<%-- Ternary operator --%>
${empty topic ? 'Add Topic' : 'Edit Topic'}

<%-- Arithmetic --%>
${price * quantity}
${total + tax}
```

## EL in Our Learning Logs Project

| Where We Use It | Example | What It Does |
|----------------|---------|-------------|
| CSS/image paths | `${pageContext.request.contextPath}/static/css/main.css` | Context-aware resource paths |
| Displaying data | `${topic.name}`, `${entry.title}` | Shows entity properties |
| Form pre-fill | `${empty topic ? '' : topic.name}` | Fills input for edit mode |
| Conditional display | `${not empty error}` | Shows error only when it exists |
| URL parameters | `${param.topicid}` | Reads `?topicid=5` from URL |
| Collection count | `${topics.size()}` | Shows number of items |
| Dynamic titles | `${empty topic ? 'Add Topic' : 'Edit Topic'}` | Changes text based on mode |

## EL vs Scriptlets — Why EL Wins

| Scriptlet | EL | Why EL Is Better |
|-----------|----|----|
| `<%= request.getAttribute("name") %>` | `${name}` | Shorter, cleaner |
| `<%= user != null ? user.getName() : "" %>` | `${user.name}` | Auto null handling |
| Requires Java knowledge | HTML-like syntax | Frontend-friendly |
| Mixes Java logic in HTML | Declarative expressions | Separation of concerns |

**The rule:** Never use scriptlets (`<% %>`) in JSP pages. Use EL (`${...}`) and JSTL tags instead. This is the modern standard since JSP 2.0.
