## Reject control characters in link headers

Previously `ParseLinkHeader` accepted raw control characters (RFC 7230 CTL: %x00-1F and %x7F) inside URI references and quoted parameter values, preserving them in parsed `WebLink` data. A Link header carrying CR or LF could therefore round-trip those bytes to consumers that re-serialize parsed values into header lines.

Now CTL bytes are rejected with `InvalidLinkHeader` in both positions, matching RFC 7230 `field-content` and `qdtext` (which keeps HTAB allowed in quoted strings). Valid headers are unaffected.
