# Reading Queue

## Unread

```dataview
TABLE title AS "Title", year AS "Year", venue AS "Venue", join(tags, ", ") AS "Tags", date_added AS "Added"
FROM "Papers"
WHERE status = "unread"
SORT date_added DESC
```

## Currently Reading

```dataview
TABLE title AS "Title", year AS "Year", venue AS "Venue", join(tags, ", ") AS "Tags"
FROM "Papers"
WHERE status = "reading"
SORT file.mtime DESC
```

## Done

```dataview
TABLE title AS "Title", year AS "Year", venue AS "Venue", rating AS "Rating", join(tags, ", ") AS "Tags"
FROM "Papers"
WHERE status = "done"
SORT rating DESC
```
