# Transactions

The `withTransaction` function in db.js is used for transactions.

It will automatically `BEGIN`, yield the client into the generator function that you give it, `COMMIT`, and `ROLLBACK` if there was a problem. If `ROLLBACK` fails, then it will remove the botched connection from the pool. 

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
