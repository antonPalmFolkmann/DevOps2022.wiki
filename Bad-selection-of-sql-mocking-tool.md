With the addition of a dedicated database abstraction layer to the system, thorough testing of the interaction between the app and the database layer was a necessity to ensure consistency in the code base. The team had originally settled on utilizing PostgreSQL for testing. Though, since this approach did not feature in memory database query testing, a tool was needed if PostgreSQL was to be used.

# sqlmock

The first tool chosen was sqlmock, due to the initial perception of the software being a promising and efficient way of testing database querying. However, upon working with the tool for multiple hours, the software was deemed unsatisfactory for this project.

The problems with the tool were:

1. Test suites. We had to write a test suite that should run just before each test was run. 
2. Overcomplicated test setup. sqlmock heavily relies on asserting statements via regular expressions. In most cases this required overcomplicating initially simple tests. This further posed the problem of the code deviating from clean code principles regarding keeping tests clean, fast and readable. The following code snippet is not simple compared to a lot of similar testing tools.
    
    ```go
    func ... {
        ...
    
    	mock.ExpectBegin()
    	mock.ExpectExec("UPDATE products").
                WillReturnResult(sqlmock.NewResult(1, 1))
    	mock.ExpectExec("INSERT INTO product_viewers").
                WithArgs(2, 3).
                WillReturnResult(sqlmock.NewResult(1, 1))
    	mock.ExpectCommit()
    
        ...
    }
    ```
    
3. Checking matching queries with regular expressions. sqlmock matched the expected SQL query using regular expressions. If the regular expressions did not match it returned an insufficient error message which took a long time to locate and fix, even though the tests themselves might be correct.

# Solution (sqlite3 memory testing)

After working on the above solution for more than 30 hours with only 3 successful tests, we decided that the tool wasn’t working as initially hoped. It was supposed to be easy and simple to write and run but it ended up being the opposite. The new method of approach was to transition from using PostgreSQL for testing to sqlite3, as this enabled in memory query testing.

This ended up being the smarter choice, as the entire test suite with functioning tests was created and pushed to the repository, with successful GitHub Actions tests, all in a span of 24 hours. If we had used this approach from the beginning it would have saved us a lot of time and effort. Below is a code snippet representing our current test code base, vastly more simple than the sqlmock approach above.

```go
func TestReadAllMessagesReturns3(t *testing.T) {
    _, service := setUpMessageTestDB()

    actual, _ := service.ReadAllMessages(10, 10)
    assert.Len(t, actual, 3)
}
```