# JSTL — JavaServer Pages Standard Tag Library

## What Is JSTL?

JSTL is a collection of useful JSP tags that encapsulate common functionality needed in JSP applications — loops, conditionals, formatting, and more. Instead of writing Java code in scriptlets, you use HTML-like tags.

```jsp
<%-- Without JSTL (scriptlet — ugly, error-prone) --%>
<% for (Topic t : topics) { %>
  <li><%= t.getName() %></li>
<% } %>

<%-- With JSTL (clean, declarative) --%>
<c:forEach var="topic" items="${topics}">
  <li>${topic.name}</li>
</c:forEach>
```

## JSTL Tag Library Types

JSTL is organized into 5 tag libraries. Each has its own prefix and URI:

| Library | Prefix | URI (Jakarta EE) | Purpose |
|---------|--------|-------------------|---------|
| **Core** | `c` | `jakarta.tags.core` | Variables, flow control, loops, output |
| **Formatting** | `fmt` | `jakarta.tags.fmt` | Date/number formatting, localization |
| **Functions** | `fn` | `jakarta.tags.functions` | String manipulation |
| **XML** | `x` | `jakarta.tags.xml` | XML processing |
| **SQL** | `sql` | `jakarta.tags.sql` | Database queries (prototyping only) |

**We use Core and Formatting.** XML and SQL tags are rarely used in production — we handle SQL through DAOs, not JSP tags.

## How to Include JSTL

Add a taglib directive at the top of your JSP file:

```jsp
<%-- Core library (you've been using this since Week 4) --%>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<%-- Formatting library (NEW this week) --%>
<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>
```

### Jakarta EE vs Java EE URIs

The lecturer's slides use the **old** Java EE URIs. Our project uses **Jakarta EE** (Tomcat 10+):

| | Lecturer's Slides (Old) | Our Project (Correct) |
|---|---|---|
| Core | `http://java.sun.com/jsp/jstl/core` | `jakarta.tags.core` |
| Formatting | `http://java.sun.com/jsp/jstl/fmt` | `jakarta.tags.fmt` |
| Functions | `http://java.sun.com/jsp/jstl/functions` | `jakarta.tags.functions` |

Using the wrong URI causes a runtime error: the taglib won't be found. Always use `jakarta.tags.*` with our setup.

### Maven Dependencies

JSTL requires two dependencies (already in our `pom.xml` since Week 4):

```xml
<!-- JSTL 3.0 API -->
<dependency>
    <groupId>jakarta.servlet.jsp.jstl</groupId>
    <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
    <version>3.0.2</version>
</dependency>

<!-- JSTL 3.0 Implementation (Glassfish) -->
<dependency>
    <groupId>org.glassfish.web</groupId>
    <artifactId>jakarta.servlet.jsp.jstl</artifactId>
    <version>3.0.1</version>
</dependency>
```

Both the Core (`c:`) and Formatting (`fmt:`) libraries are included in these dependencies. No new Maven changes needed for Week 6.

## What We've Used So Far (Weeks 4-5)

| Tag | Purpose | Example |
|-----|---------|---------|
| `<c:forEach>` | Loop over collections | `<c:forEach var="topic" items="${topics}">` |
| `<c:if>` | Single condition check | `<c:if test="${not empty error}">` |

## What's New This Week

| Tag | Purpose | Example |
|-----|---------|---------|
| `<c:out>` | XSS-safe output | `<c:out value="${topic.name}" />` |
| `<c:choose>/<c:when>` | Multi-branch conditional | Like Java's if/else-if/else |
| `<c:set>` | Store a variable | `<c:set var="count" value="${topics.size()}" />` |
| `<fmt:formatDate>` | Format dates | `<fmt:formatDate value="${topic.createdAt}" pattern="MMM d, yyyy" />` |

Each of these is covered in detail in the following reference files.
