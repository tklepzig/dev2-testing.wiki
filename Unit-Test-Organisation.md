## 1. One test-class for one implementation-**class** with multiple test methods
~~~
public class CalculatorTests
{
    void Divide_should_return_2_for_10_and_5()
    {
        //arrange

        //act

        //assert
    }

    void Divide_should_throw_exception_by_dividing_by_zero()
    {
        //arrange

        //act

        //assert
    }
}
~~~

## 2. One test-class for one implementation-**method** and input
~~~
public class Dividing_10_by_5_is_2
{
    void arrange()
    {
    }

    void act()
    {
    }

    void assert()
    {
    }
}

public class Dividing_10_by_0_throws_exception
{
    void arrange()
    {
    }

    void act()
    {
    }

    void assert()
    {
    }
}
~~~
