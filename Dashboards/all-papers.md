# All Papers

## Full List

```dataview
TABLE title AS "Title", year AS "Year", venue AS "Venue", status AS "Status", rating AS "Rating", join(tags, ", ") AS "Tags"
FROM "Papers"
SORT year DESC
```

## By Year

```dataview
TABLE length(rows) AS "Count"
FROM "Papers"
GROUP BY year
SORT year DESC
```

## By Venue

```dataview
TABLE length(rows) AS "Count"
FROM "Papers"
GROUP BY venue
SORT length(rows) DESC
```
