I would break these helpers out into their own separate tests: Compose an email; Delete an email; Move an email; Search email

This would allow me to pick and choose which tests I want to run and add them into the **suites** folder. In the suites folder, I would have a class that would run each test so that a failure in deleting an email doesn't mean that composing an email would fail as well, for example:

```
import org.junit.runner.RunWith;
import org.junit.runners.Suite;

@RunWith(Suite.class)

@Suite.SuiteClasses({
   ComposeEmail.class,
   DeleteEmail.class,
   MoveEmail.class,
   SearchEmail.class
})

public class JunitTestSuite {   
}
```

I would also add properties into the `webdriver.properties` file such as the browser being tested and the `baseURL`.