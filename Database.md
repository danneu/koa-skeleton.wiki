Database functions are located in db.js. This is also a good place to dump your queries until you decide it makes sense to begin factoring out similar queries into their own files.

# Querying

db.js has a simple `query` function that returns the Result object from https://github.com/brianc/node-postgres. 

``` javascript
exports.getLatestUsers = function*() {
  var sql = 'SELECT * FROM users ORDER BY created_at DESC LIMIT 10';
  var result = yield query(sql);
  return result.rows;
};
```

However, since most queries involve returning either `result.rows` or `result.rows[0]`, db.js also provides `queryMany` and `queryOne` which do it for you:

``` javascript
// Returns array of User objects
exports.getLatestUsers = function*() {
  var sql = 'SELECT * FROM users ORDER BY created_at DESC LIMIT 10';
  return yield queryMany(sql);
};

// Returns one User object
exports.getLatestUser = function*() {
  var sql = 'SELECT * FROM users ORDER BY created_at DESC LIMIT 1';
  return yield queryOne(sql);
};
```

# Transactions

The `withTransaction` function in db.js is used for transactions.

It will automatically `BEGIN`, yield the client into the generator function that you give it, `COMMIT`, and `ROLLBACK` if there was a problem. If `ROLLBACK` fails, then it will remove the botched connection from the pool. 

**Note**: Since `withTransaction` is implemented on top of `withClient`, it will keep retrying the transaction upon deadlock.

The classic example of transferring money between two bank accounts could look something like this:

``` javascript
exports.transferFunds = function*(fromAccountId, toAccountId, amount) {
  assert(Number.isInteger(fromAccountId));
  assert(Number.isInteger(toAccountId));
  assert(Number.isInteger(amount));

  var updateSql = `
    UPDATE accounts
    SET balance = balance + $2
    WHERE id = $1
    RETURNING *
  `;

  return yield withTransaction(function*(client) {
    // Update the accounts in parallel
    let results = yield {
      fromAccountResult: client.queryPromise(updateSql, [fromAccountId, -amount]),
      toAccountResult: client.queryPromise(updateSql, [toAccountId, amount])
    };

    let updatedFromAccount = results.fromAccountResult.rows[0];
    let updatedToAccount = results.toAccountResult.rows[0];

    // Return the updated account records
    return { fromAccount: updatedFromAccount, toAccount: updatedToAccount };
  });
};
```
