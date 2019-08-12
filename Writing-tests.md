There are a few rules you must follow when writing unit tests.

> Each test function must start with `Test`

eg
```bash
# Treated like a unit test
function Test_A {
}
# Treated like a unit test
function TestABC {
}
# Not a unit test
function ABC {
}
```

This way you can write helper functions eg
```bash
# ignored by the tester
function createConnection {
 echo "Creating a network connection"
}

# ran by the tester
function Test_Connection {
  createConnection
  echo "Manipulating connection"
}

# ran by the tester
function Test_AnotherConnection {
 createConnection "A parameter"
 echo "Manipulating another connection"
}
```

As you can see above test don't need to have Assertions however that defeats the purpose of unit tests. So lets include some.

* `Assert`
* `Assert`
* `Assert`
* `Assert`


