# Custom Error Pages in Jakarta EE Web Applications

## Why Custom Error Pages?

When a user visits a URL that doesn't exist (like `/learning-logs/nonexistent`), Tomcat shows its **default 404 page**. This is a problem:

| Issue | Default 404 | Custom 404 |
|-------|------------|------------|
| **Appearance** | Raw HTML with Tomcat branding | Matches your app's design |
| **Security** | Shows server version (e.g., "Apache Tomcat/10.1.34") | No server details exposed |
| **User experience** | Dead end — no navigation links | "Go to Topics" link to get back |
| **Professionalism** | Looks like a broken/unfinished site | Looks intentional and polished |

## How It Works

### 1. Create the Error Page

Create `error404.jsp` in `src/main/webapp/` (NOT in `WEB-INF/views/`).

**Why outside WEB-INF?** Files in `WEB-INF/` are protected from direct access — they can only be reached through a servlet forward. Error pages are served directly by the container (Tomcat), so they must be in a publicly accessible location.

**Why JSP, not HTML?** We use JSP so we can use `${pageContext.request.contextPath}` for the "Go to Topics" link. A static HTML file would need a hardcoded path like `/learning-logs/topic`, which breaks if the context path changes.

### 2. Configure web.xml

The `<error-page>` element in `web.xml` tells Tomcat which page to show for specific HTTP error codes:

```xml
<error-page>
    <error-code>404</error-code>
    <location>/error404.jsp</location>
</error-page>
```

- `<error-code>` — the HTTP status code to handle
- `<location>` — path to the error page, relative to the webapp root (starts with `/`)

### 3. web.xml Is Read Automatically

Unlike Java files, `web.xml` doesn't need compilation. The server reads it directly when the application deploys. Changes to `web.xml` take effect on the next deployment (restart the server).

## HTTP Error Codes You Can Handle

| Code | Name | When It Happens |
|------|------|----------------|
| **404** | Not Found | User visits a URL that doesn't map to any servlet or resource |
| **500** | Internal Server Error | Unhandled Java exception in a servlet |
| **403** | Forbidden | User tries to access a restricted resource |
| **405** | Method Not Allowed | GET request to a servlet that only has doPost (or vice versa) |

### Why We Only Handle 404

For **development**, we want to see stack traces for 500 errors — they help us debug. A custom 500 page would hide the error details. In **production**, you'd add custom pages for 500, 403, etc.

## Error Page Structure

Our `error404.jsp` is a standalone page — no header, navbar, or footer from the app layout. The user is "lost" (they hit a non-existent URL), so we keep it simple:

```
┌─────────────────────────────┐
│                             │
│           404               │  ← Large, colored heading
│                             │
│  Oops! Page Not Found:      │  ← Explanation
│  Learning Logs              │
│                             │
│     [ Go to Topics ]        │  ← Navigation back to the app
│                             │
└─────────────────────────────┘
```

The page uses its own CSS (linked from `static/css/error.css`) rather than `main.css` because:
- It doesn't use the app layout (no header/navbar/footer)
- It needs centered, minimal styling
- Keeping styles separate avoids loading unnecessary CSS

## Error Page CSS

The error page has its own stylesheet (`error.css`) to maintain separation of concerns. It uses the same color variables philosophy as the rest of the app but defines its own simple layout for the centered error content.

## File Locations

```
src/main/webapp/
├── error404.jsp              ← Error page (accessible directly)
├── static/css/error.css      ← Error page styles
└── WEB-INF/
    ├── views/                ← Regular JSPs (protected, need servlet forward)
    │   ├── topic-list.jsp
    │   └── ...
    └── web.xml               ← Error page config goes here
```

## Exception-Based Error Handling

You can also map specific Java exceptions to error pages:

```xml
<error-page>
    <exception-type>java.lang.NullPointerException</exception-type>
    <location>/error500.jsp</location>
</error-page>
```

We don't use this in our project (we want to see stack traces for debugging), but it's available for production apps.
