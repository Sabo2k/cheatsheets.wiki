# Threads

# JUnit

### @BeforeClass
- prepares everything for the test case
- only called once

### @AfterClass
- deletes data created for the test
- only called once

### @Before
- prepares everything for the test case
- called before every test case

### @After
- deletes data of the test case 
- called after every test case

### @Test
- contains test case 

### Complete Example
```java
/**
 * @name CalculatorTest
 * @brief simple test class example 
 */
public class CalculatorTest 
{
    private Calculator calculator;

    /**
     * @name pre_class
     * @brief prepares everything for the test case, 
     *        only called once
     */
    @BeforeClass
    public static void pre_class()
    {
        System.out.println("@BeforeClass");
    }

    /**
     * @name post_class
     * @brief deletes data created for the test, 
     *        only called once
     */
    @AfterClass
    public static void post_class()
    {
        System.out.println("@AfterClass");
    }

    /**
     * @name setUp
     * @brief prepares everything for the test case, 
     *        called before every test case
     */
    @Before
    public void setUp()
    {
        System.out.println("@Before");
        calculator = new Calculator();
    }

    /**
     * @name tearDown
     * @brief deletes data of the test case 
     *        called after every test case
     */
    @After
    public void tearDown()
    {
        System.out.println("@After");
        calculator = null;
    }

    /**
     * @name test_1
     * @brief tests addition
     */
    @Test
    public void testAdd()
    {
        System.out.println("@Test - Addition");
        int result = calculator.add(2, 3);
        assertEquals(5, result);
    }

    /**
     * @name test_2
     * @brief tests subtraction
     */
    @Test
    public void testSubtract()
    {
        System.out.println("@Test - Subtraktion");
        int result = calculator.subtract(5, 2);
        assertEquals(3, result);
    }
}

```