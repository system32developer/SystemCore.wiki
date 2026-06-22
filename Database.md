# Database Types

You can select a specific database type (the default is `mysql`). Depending on the implementation, support for remote databases may need to be enabled by the developer using this library.

Currently supported database types:
- `mysql`
- `mariadb`
- `sqlite`

For `mysql`, you do not need to manually specify connection details such as the host, port, username, or password unless the plugin explicitly supports remote connections. These options will only appear when remote database support is available.

## Optional Connection Pool Settings

| Parameter | Default | Description |
| --- | --- | --- |
| `maximumPoolSize` | `10` | Maximum number of connections in the pool. |
| `minimumIdle` | `2` | Minimum number of idle connections kept available. |
| `idleTimeout` | `600000L` | Idle timeout in milliseconds. |
| `connectionTimeout` | `30000L` | Maximum wait time for a connection in milliseconds. |
| `maxLifetime` | `1800000L` | Maximum lifetime of a connection in milliseconds. |
| `isAutoCommit` | `false` | Enables or disables auto-commit. |
| `transactionIsolation` | `TRANSACTION_REPEATABLE_READ` | Transaction isolation level. |

### `Transaction Isolation options`

Controls the transaction isolation level used by the database connection.

Available values:

| Value | Description |
| --- | --- |
| `TRANSACTION_NONE` | No transaction support. |
| `TRANSACTION_READ_UNCOMMITTED` | Allows dirty reads, non-repeatable reads, and phantom reads. |
| `TRANSACTION_READ_COMMITTED` | Prevents dirty reads but allows non-repeatable reads and phantom reads. |
| `TRANSACTION_REPEATABLE_READ` *(default)* | Prevents dirty and non-repeatable reads but may allow phantom reads. |
| `TRANSACTION_SERIALIZABLE` | Highest isolation level. Prevents dirty reads, non-repeatable reads, and phantom reads, but may reduce performance due to increased locking. |