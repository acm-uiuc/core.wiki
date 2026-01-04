Core uses Amazon DynamoDB as its primary data store. This document covers how to work with DynamoDB in the context of the application.

## DynamoDB Client

The system provides a configured DynamoDB client through the `fastify` instance passed to each plugin:

```typescript
// The client is available in route handlers
const { dynamoClient } = fastify;
```

## Key DynamoDB Tables

The system uses several DynamoDB tables:

- **infra-core-api-events** - Calendar events
- **infra-core-api-iam-assignments** - User and group role mappings
- **infra-core-api-user-info** - Membership and user data
  - This table (not Entra ID or Redis) should be considered authoritative for paid membership data.
- **infra-core-api-stripe-links** - Stripe payment links
- **infra-core-api-cache** - Caching system

Table names are defined in `src/common/config.ts`.

## Basic DynamoDB Operations

The system uses the AWS SDK v3 for DynamoDB operations. Refer to the [AWS SDK Documentation](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/dynamodb/) for details.

### Using the Cache System

> [!NOTE]  
> We now also have a Redis-based cache, which implements similar semantics.

The system includes a DynamoDB-based caching system:

```typescript
import { getItemFromCache, insertItemIntoCache } from "./functions/cache.js";

// Get cached item
const cachedData = await getItemFromCache(dynamoClient, "cache-key");
if (cachedData) {
  return cachedData;
}

// If not cached, get fresh data and cache it
const freshData = await getFreshData();
const expireAt = new Date();
expireAt.setTime(expireAt.getTime() + 3600000); // 1 hour
await insertItemIntoCache(dynamoClient, "cache-key", freshData, expireAt);
```

If the data can be cached locally per-lambda, you can also use the `fastify.nodeCache` object which implements the [node-cache](https://www.npmjs.com/package/node-cache) class.

## Best Practices

1. **Use marshall/unmarshall**: Always use the `marshall` and `unmarshall` functions to convert between JavaScript objects and DynamoDB format.

2. **Handle Edge Cases**: Always check if items exist before using them.

3. **Use Transactions**: For operations that need atomicity, use DynamoDB Conditional Checks or Transactions. Remember that race conditions can easily crop up in a Lambda-based distributed system!

4. **Error Handling**: Use try/catch blocks and custom error types for database operations.

5. **Data Retention**: Delete records which are no longer need from DynamoDB (and potentially archive them to S3 using the pre-existing archival module) for cost and performance.
