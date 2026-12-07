# NewsApto

An iOS news reader that merges six sources into one feed: NewsAPI, The Guardian, The New York Times, GNews, NewsData.io and Hacker News.

## Features

- Duplicate stories are removed and articles ranked by recency, source authority, topic diversity and reading habits
- Search with source, category and date filters
- Reading list that works offline
- English and Turkish

## Implementation notes

- One adapter per provider behind a shared protocol, so source-specific formats stay out of the UI
- URLSession with retry and exponential backoff
- Core Data persistence, Swift concurrency
- No third-party dependencies

## Running it

Requires iOS 26 and a matching Xcode.

```bash
cp Config/Secrets.xcconfig.example Config/Secrets.xcconfig
```

Add the API keys for the sources you want, open `NewsApto.xcodeproj` and run the `NewsApto` scheme.
