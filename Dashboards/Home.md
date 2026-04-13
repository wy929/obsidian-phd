# PhD Research Hub

## Quick Actions

- [[Templates/paper|New Paper Note]]
- [[Dashboards/reading-queue|Reading Queue]]
- [[Dashboards/by-topic|Browse by Topic]]
- [[Dashboards/all-papers|All Papers]]

---

## Recent Papers

```dataview
TABLE title AS "Title", year AS "Year", venue AS "Venue", status AS "Status"
FROM "Papers"
SORT file.ctime DESC
LIMIT 10
```

## Unread Queue

```dataview
LIST title
FROM "Papers"
WHERE status = "unread"
SORT file.ctime DESC
```

## Latest Digests

```dataview
TABLE source AS "Source", date AS "Date"
FROM "Digests"
SORT file.ctime DESC
LIMIT 5
```

## Latest News

```dataview
TABLE source AS "Source", date AS "Date"
FROM "News"
SORT file.ctime DESC
LIMIT 5
```

## Stats

```dataview
LIST length(rows) AS "Count"
FROM "Papers"
GROUP BY status
```
