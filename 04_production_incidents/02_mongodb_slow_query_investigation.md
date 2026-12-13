# Production Incident: MongoDB Slow Query Investigation

## 1. Incident Summary

Customer application users reported issues while searching for orders through the application UI.

Order details were taking longer than expected to load and were not being fetched properly.

The issue was investigated from the MongoDB side to identify possible database query performance bottlenecks.

## 2. Initial Investigation

The following MongoDB commands were used to investigate existing indexes and query execution.

### Check Existing Indexes

```javascript
db.orders.getIndexes();
```

This command displays the indexes configured on the orders collection.

### Analyze Query Execution

```javascript
db.orders.find({
    orderId: "ORD1002"
}).explain("executionStats");
```

The execution statistics help identify:

- Query execution time.
- Number of documents examined.
- Number of index keys examined.
- Number of documents returned.
- Whether MongoDB uses COLLSCAN or IXSCAN.

## 3. Identify Query Performance Issues

Example execution statistics:

```javascript
{
    executionStats: {
        executionTimeMillis: 300,
        totalDocsExamined: 100000,
        totalKeysExamined: 0,
        nReturned: 1
    }
}
```

### Observations

- MongoDB examined 100,000 documents.
- Only one document was returned.
- No index keys were examined.
- Query execution took approximately 300 milliseconds.

This indicated that the query was examining a large number of documents without using a suitable index.

## 4. Index Investigation and Optimization

Existing indexes were reviewed to identify missing or unsuitable indexes for frequently executed queries.

### Create Single-Field Index

For queries frequently filtering by orderId:

```javascript
db.orders.createIndex({
    orderId: 1
});
```

### Create Compound Index

For queries filtering by multiple fields:

```javascript
db.orders.createIndex({
    status: 1,
    customer: 1
});
```

The index fields and their order were finalized based on actual application query patterns, with support from the Development team.

## 5. Verify Query Performance

After index creation, execution statistics were reviewed again.

```javascript
db.orders.find({
    orderId: "ORD1002"
}).explain("executionStats");
```

Expected improvements:

- Query uses a suitable index (IXSCAN).
- Fewer documents examined.
- Reduced query execution time.
- Improved database query performance.

Actual improvements should be confirmed by comparing before-and-after execution statistics.

## 6. Resolution

The issue was investigated from the MongoDB side.

With support from the Development team:

1. Frequently used query filters were reviewed.
2. Existing indexes were analyzed.
3. Suitable single-field indexes were added.
4. Compound indexes were added for relevant multi-field query patterns.
5. Query execution plans were reviewed after index creation.

These index optimizations were intended to improve order retrieval performance in the application UI.

## 7. Key Troubleshooting Commands

```javascript
// Check indexes
db.orders.getIndexes();

// Analyze query execution
db.orders.find({orderId: "ORD1002"})
    .explain("executionStats");

// Create single-field index
db.orders.createIndex({orderId: 1});

// Create compound index
db.orders.createIndex({status: 1, customer: 1});

// Check current database operations
db.currentOp({active: true});
```

## 8. MongoDB Performance Monitoring Utilities

MongoDB Performance Investigation Summary

The following tools are useful during slow-query investigations:

| Command | Purpose |
|---|---|
| mongostat 1 | Overall database activity |
| mongotop 1 | Collection-level read/write activity |
| db.currentOp() | Identify running database operations |
| db.serverStatus() | Review server-level statistics |
| explain("executionStats") | Analyze individual query execution |
| db.orders.getIndexes() | Review existing indexes |

## 8. Interview Key Points

- Customer users reported issues while retrieving order details through the application UI.
- Investigate MongoDB queries responsible for order retrieval.
- Check existing indexes before creating new ones.
- Use explain("executionStats") to investigate query execution.
- Understand COLLSCAN and IXSCAN.
- Review totalDocsExamined and totalKeysExamined.
- Use single-field indexes for suitable individual field queries.
- Use compound indexes for suitable multi-field query patterns.
- Coordinate index optimization with the Development team.
- Validate query performance after index creation.
- Avoid creating unnecessary indexes because indexes consume storage and add write overhead.
- Use mongostat to monitor overall MongoDB activity.
- Use mongotop to identify collection-level read/write activity.
- Use db.currentOp() to investigate long-running operations.
- Use explain("executionStats") to identify COLLSCAN and IXSCAN.
- Review existing indexes before creating new indexes.
- Coordinate single-field and compound index optimization with the Development team.
- Compare execution statistics and application response times after optimization.
