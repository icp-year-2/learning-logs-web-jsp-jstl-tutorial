# JSTL Formatting Tags — Date and Number Formatting

The formatting tag library (`fmt:`) provides tags for formatting dates, numbers, and handling internationalization.

```jsp
<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>
```

## `<fmt:formatDate>` — Date Formatting

Converts a Java `Date` or `Timestamp` object into a human-readable string.

### Basic Usage

```jsp
<%-- Raw timestamp output --%>
${topic.createdAt}
<%-- Shows: "2026-03-24 10:30:15.0" (ugly, confusing for users) --%>

<%-- Formatted output --%>
<fmt:formatDate value="${topic.createdAt}" pattern="MMM d, yyyy" />
<%-- Shows: "Mar 24, 2026" (clean, readable) --%>
```

### Pattern Symbols

The `pattern` attribute uses Java's `SimpleDateFormat` symbols:

| Symbol | Meaning | Example Output |
|--------|---------|---------------|
| `yyyy` | 4-digit year | 2026 |
| `yy` | 2-digit year | 26 |
| `MMMM` | Full month name | March |
| `MMM` | Abbreviated month | Mar |
| `MM` | Month number (zero-padded) | 03 |
| `M` | Month number | 3 |
| `dd` | Day of month (zero-padded) | 05 |
| `d` | Day of month | 5 |
| `EEEE` | Full day of week | Monday |
| `EEE` | Abbreviated day of week | Mon |
| `HH` | Hour (24-hour, zero-padded) | 14 |
| `hh` | Hour (12-hour, zero-padded) | 02 |
| `mm` | Minutes | 30 |
| `ss` | Seconds | 45 |
| `a` | AM/PM | PM |

### Common Patterns

| Pattern | Example Output | Use Case |
|---------|---------------|----------|
| `MMM d, yyyy` | Mar 24, 2026 | Our topic list (default) |
| `dd/MM/yyyy` | 24/03/2026 | European date format |
| `yyyy-MM-dd` | 2026-03-24 | ISO/database format |
| `EEEE, MMMM d, yyyy` | Monday, March 24, 2026 | Full formal date |
| `MMM d, yyyy h:mm a` | Mar 24, 2026 2:30 PM | Date with time |
| `EEE, MMM d` | Mon, Mar 24 | Short format |
| `HH:mm:ss` | 14:30:45 | Time only |

### Attributes

| Attribute | Required | Purpose |
|-----------|----------|---------|
| `value` | Yes | The Date/Timestamp to format |
| `pattern` | No | Custom format pattern (overrides `type`) |
| `type` | No | Predefined format: `date`, `time`, or `both` |
| `dateStyle` | No | Predefined style: `short`, `medium`, `long`, `full` |
| `var` | No | Store result in a variable instead of outputting |

### Using `type` Instead of `pattern`

```jsp
<%-- Using predefined types --%>
<fmt:formatDate value="${topic.createdAt}" type="date" dateStyle="medium" />
<%-- Output: Mar 24, 2026 --%>

<fmt:formatDate value="${topic.createdAt}" type="date" dateStyle="long" />
<%-- Output: March 24, 2026 --%>

<fmt:formatDate value="${topic.createdAt}" type="both" />
<%-- Output: Mar 24, 2026 10:30:15 AM --%>
```

### Storing in a Variable

```jsp
<%-- Store formatted date in a variable for reuse --%>
<fmt:formatDate value="${topic.createdAt}" pattern="MMM d, yyyy" var="formattedDate" />
<p>Created on: ${formattedDate}</p>
<input type="hidden" name="date" value="${formattedDate}" />
```

## `<fmt:parseDate>` — Parse Date Strings

Converts a date string back into a Date object. Useful when you receive dates as strings.

```jsp
<%-- Parse a string into a Date object --%>
<fmt:parseDate value="2026-03-24" pattern="yyyy-MM-dd" var="parsedDate" type="date" />

<%-- Then format it differently --%>
<fmt:formatDate value="${parsedDate}" pattern="MMMM d, yyyy" />
<%-- Output: March 24, 2026 --%>
```

## `<fmt:formatNumber>` — Number Formatting

Formats numbers with specific patterns (currency, percentage, decimal places):

```jsp
<%-- Currency formatting --%>
<fmt:formatNumber value="1250003.35" type="currency" />
<%-- Output: $1,250,003.35 --%>

<%-- Percentage --%>
<fmt:formatNumber value="0.85" type="percent" />
<%-- Output: 85% --%>

<%-- Specific decimal places --%>
<fmt:formatNumber value="3.14159" maxFractionDigits="2" />
<%-- Output: 3.14 --%>
```

## How We Use Formatting in Learning Logs

In `topic-list.jsp`, each topic shows its creation date:

```jsp
<%-- Import the fmt taglib (TODO 1) --%>
<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>

<%-- Inside the forEach loop (TODO 2) --%>
<span class="date">
  <fmt:formatDate value="${topic.createdAt}" pattern="MMM d, yyyy" />
</span>
```

The `topic.createdAt` field is a `java.sql.Timestamp` (set by MySQL's `DEFAULT CURRENT_TIMESTAMP`). `<fmt:formatDate>` converts this to a clean "Mar 24, 2026" string for display.
