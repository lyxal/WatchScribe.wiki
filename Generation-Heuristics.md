This serves as a list of all the regex/command generation tricks WatchScribe implements. This also can double as a regex tips page for watch/blacklist commands.

## Generic Text Regex

* WatchScribe description: "Auto-generated regex"
* Relevant to commands: `watch`, `blacklist-keyword`
* Generated when: Any text is selected

For any sequence of text `t`, the simplest regex option is to:

1. Lowercase `t`
2. Replace spaces (`" "`) in `t` with `[\W_]*+` UNLESS
3. The next character after a space is part of the `\W` (non-word - `[^A-Za-z0-9_]`) regex group.

This procedure helps ensure that something like `spam---TeXt` is caught if the original offending text was `SPAM TEXT`.

Step 3 of the procedure makes sure that non-letters are intentionally matched - `[\W_]*+` consumes _all_ non-word characters, even if it's desired to explicitly catch a non-word character.

Say for example you wanted to catch `Spam & Text`. The regex `spam[\W_]*+&[\W_]*+text` would not match. The `&` would be consumed by `spam[\W_]*+`. `spam[\W_]*` would leave the `&` ready to be matched by the `&` in the regex.


## Generic Text Regex - Symbolless Variation

* WatchScribe description: "Symbol Consuming Text Regex"
* Relevant to commands: `watch`, `blacklist-keyword`
* Generated when: Any text is selected, and there's `\W` characters in the text.

Sometimes, it may happen that you don't care to catch symbols in text. E.g. if you've selected `SPAM----TEXT` and you don't actually want the `----`, generating `spam[\W_]*----[\W_]*+text` would be incorrect. 

Therefore, when there are `\W` characters in selected text, a version of the generic text regex that doesn't care about _any_ `\W` characters will be generated alongside the original. The previous example of `SPAM----TEXT` would generate `spam[\W_]*+text`

## Default URL

* WatchScribe description: "Normal URL Regex"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: Any portion of a link HTML element is selected in FIRE, or the selected text looks like a link

The default way to generate a regex for a URL is to simply drop the protocol (i.e `https://www.` or `http://www.`), and replace `.`s with `\.`.

Text is considered to "look" like a link if:

1. It matches the regex `^[a-zA-Z0-9_\-]*(\.[a-zA-Z0-9_\-]*)+$`, AND
2. Removing any `.`s doesn't result in a number, AND
3. Running the JavaScript code `new URL(text)` does not error

## Default URL - Optionalised TLDs Variant

* WatchScribe description: "URL Regex with Subsequent TLDs Optional"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: The default URL regex would be generated, and the URL contains more than one tld (e.g. `spamsite.com.au`).

For example:

```
spamsite.com.au --> spamsite\.com(?:\.au)
```

This allows both `spamsite.com` and `spamsite.com.au` to be matched from the one regex.

## URL Hostname Without TLD

* WatchScribe description: "Hostname without TLD (Full)" OR "Link Text with Negative Lookahead for TLD"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: Any portion of a link HTML element is selected in FIRE, or the selected text looks like a link

Sometimes, you'll want to match both the entirety of a URL, and the second-level domain (i.e. the link without the `.com`s, `.au`s, `.whatever`s). Problem is that just matching the SLD will match the SLD _and_ the full link. It's (very strongly) preferred that SLD and full URL matches be distinct. Therefore, a regex is generated that matches the SLD, but has a negative lookahead (`(?!)`) for the TLD portion.

For example, the URL `spamsite.com.au` would have the regex `spamsite(?!\.com\.au)` generated to match `spamsite` separately to `spamsite.com.au`.

## URL Hostname Without TLD - Optionalised TLDs Variant

* WatchScribe description: "Hostname without TLD (Divided)"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: Any portion of a link HTML element is selected in FIRE, or the selected text looks like a link

This is kind of like the union of "URL Regex with Subsequent TLDs Optional" and "Hostname without TLD (Full)". It'll generate a negative lookahead, but with the TLDs chained in optional groups.


For example:

```
spamsite.com.au --> spamsite(?!\.com(?:\.au))
```

## Displayed Link Text

* WatchScribe description: "Displayed Link Text"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: Any portion of a link HTML element is selected in FIRE

This isn't a special type of regex, but a WatchScribe convenience feature. When you have any part of a link HTML element selected, WatchScribe will generate text regex(es) for the entire link text.

## Selected Link Text

* WatchScribe description: "Selected Link Text"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: Any portion of a link HTML element is selected in FIRE

This isn't a special type of regex, but a WatchScribe convenience feature. When you have any part of a link HTML element selected, WatchScribe will generate text regex(es) for only the selected link text. This is exactly the same as the default text generation, but labelled better so you know which context it came from.

## Case Insensitive ID from URL

* WatchScribe description: "Selected Link Text"
* Relevant to commands: `watch`, `blacklist-website`
* Generated when: Any portion of a link HTML element is selected in FIRE

Sometimes, you'll want to match just an ID portion of a URL. For example, a post or account from a website that would otherwise not be spam (e.g. social media, link shorteners). A case-insensitive regex will be generated for the ID, alongside a comment indicating the hostname of the site.

IDs can be detected in three ways:

1. If a URL has 2 path segements AND
  - The last path segment is all numbers OR
  - The last path segment is <= 15 characters AND matches the regex `[a-zA-Z0-9_-]{4,15}`
2. If a URL has more than 2 path segments AND the last path segment matches the regex `[a-zA-Z0-9_-]{6,12}`
3. You've selected the last path segment of a link element where the link text == the link URL.

For example, the URL `https://short.links/mD3kfM` would generate the regex `(?-i:mD3kfM)(?# short.links)`.

## Username

* WatchScribe description: "Username Text"
* Relevant to commands: `watch`, `blacklist-keyword`
* Generated when: The username link in the FIRE pop-up is selected

This isn't a special type of regex, but a WatchScribe convenience feature. When you have any part of the username HTML element selected, WatchScribe will generate a case-insensitive regex for the entire username text.