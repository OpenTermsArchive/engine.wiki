## Email address obfuscation

Some services use services such as [Cloudflare Email Address Obfuscation](https://support.cloudflare.com/hc/en-us/articles/200170016-What-is-Email-Address-Obfuscation-) to help in spam prevention by hiding email addresses from harvesters and others bots while remaining visible to the site visitors.

If we don't wait until the document is loaded and scripts are executed we can record the following type of blink.

### Example of recorded blink

**HTML file**

```html
<a href="mailto:dpo.airmalta@airmalta.com">dpo.airmalta@airmalta.com</a>
```

**Recorded blink on Markdown file**

Two successive versions of Markdown recorded versions:

```markdown
[dpo.a\[email protected\]](https://airmalta.com/cdn-cgi/l/email-protection#removed).
```

```markdown
[\[email protected\]](https://airmalta.com/cdn-cgi/l/email-protection#removed).
```

**Wished Markdown file**

```
[\[email protected\]](https://airmalta.com/cdn-cgi/l/email-protection#removed).
```

### Solution

Add `executeClientScript: true` in your declaration file.

```json
{
  "name": "Air Malta",
  "documents": {
    "Privacy Policy": {
      "fetch": "...",
      "select": "...",
      "remove": "...",
      "executeClientScript": true
    }
  }
}
```

## Language links

Language links are irrelevant and are likely to change

### Examples

- https://github.com/OpenTermsArchive/france-elections-versions/commit/41af8ca97b9c3a515e84b062bd19a68b44cc71dc
- https://github.com/OpenTermsArchive/france-elections-versions/commit/83e2765ab63e036b8c73e9690b002eb7f8a9a758

## Blinking relative dates

Some services will generate relative dates, such as “last modified 23 days ago”. Obviously, these change frequently.

They should be replaced by an absolute date. Most of the time, this absolute date is available as an attribute of the HTML element and you can replace its contents with a filter.

## Query parameters changes

### Examples

- https://github.com/OpenTermsArchive/france-elections-versions/commit/38f1740c3c32428335800135452ddd845b844fff

## Whitespaces changes

Empty lines that are added or removed.

### Examples

- https://github.com/OpenTermsArchive/france-elections-versions/commit/7f0acd0410680fcde45cf860dada6d207bafc0b3#diff-1bcc70b33d5c2805d555eeab515256479271d4250e32bc197e14d9a7907ac5ee