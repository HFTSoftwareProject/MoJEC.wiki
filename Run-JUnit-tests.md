# Run JUnit test
To run the JUnit tests you need to upload the JUnit and Task classes using the ```POST /v1/task``` and the ```POST /v1/unittest``` resources.

**Important:**
Currently the only differentiation between the to-be-tested classes and the JUnit classes is the class name. The JUnit tests should end with "Test". All other java classes are treated as task hand-ins.

Afterwards the test can be triggered with the request ```POST /v1/test```. The Result can be viewed on the ```GET /v1/results``` resource.
