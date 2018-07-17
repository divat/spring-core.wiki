AOP:
It's cross-cutting concern deisgn pattern. 
Crosscutting concern is a concern which is applicable throughout the application and
it affects the entire application.
For ex: logging, security and transaction management

AOP Concepts:
1. Aspect - Aspect is a class that implements the enterprise application concerns that cut across multiple 
classes.
2. Join Point - A join point is a specific point in the application such as method execution, exception handling and changing object
variable values etc. Join point is always the execution of a method.
3. Advice - Advices are actions taken for a particular join point.
4. Pointcut - Pointcut are expressions that is matched with join points.

AOP Advice Types:
1. Before Advice - These advices run before the execution of join point methods. We can use 
@Before annoation to mark an advice type as Before advice.
2. After(finally) advice - An advice that gets executed after the join point method.
3. After Returning advice - Sometimes we want advice methods to execute only if the join point method
executes normally.
4. After Throwing advice - This advice gets executed only when joint point method throws excpetion.
5. Around advice - This advice surrounds the join point method and we can also choose whether to
execute the joint point method or not. We can write advice code that gets executed before and after the
execution of the joint point method.