**Characteristics of Lambda Functions:**

1.Its an anonymous class ,it doesn’t have name ,modifiers and return types.

2.Lamba Expression can have any number of parameters and any number of lines in a parenthesis.If multiple parameters is passed,then they can be separated by a ‘,’ 

3.If only 1 parameter is passed,then parenthesis is optional.

4.If the parameter can be guessed by Compiler,then datatype is not required.(This is called as Type Inference)

5.If we need to return data from the lambda function, then no need to mention ‘return’ explicitly.


**Advantages of Lambda functions:**

1.To enable Functional Programming 

2.More readable,concise,maintainable code

3.To use API’s very easily and effectively

4.To enable Parallel Processing


**Applications of Lambda:**

1.In User defined Functional Interfaces,(We can use the same functional interface for similar lambda implementations).

2.In Prebuilt Interfaces -(Interfaces containing only 1 Abstract Method)(Ex:Comparator,Runnable,UserDefined Functional Interfaces)

**Functional Interface:**

1.Functional Interfaces are used to invoke Lambda function.(because lambda function doesn't have name, so we need some method name to invoke and that too only 1 method should be present).

2.Rule for Functional Interfaces is it should have only 1 Abstract method,but it can have any number of default or static methods.

3.To denote a Interface as Functional Interface , we use @FunctionalInterface Annotation (It will force an Interface to contain only 1 abstract method).

**Default Function:**

1.An Interface can have 1 or more number of default methods in an interface.

Example of Default Function:


     interface InterfaceName{
       default String method1(){
          return "My Name is Method1";
       }
       default String method2(){
          return "My Name is Method2";
       }
     }

2.If multiple Interface have the same default method, then it will create a conflict.To avoid it we need to override interface in the following way

 <table>
 <tr>
  <td>
      This is Overriding the interface method

      interface Interface1 {
         default String method1(){
          return "Interface1::Method1";
         }
       }

      interface Interface2 {
       default String method1(){
          return "Interface2::Method1";
       }
     }
     class InterfaceImpl implements Interface1,Interface2{
        public String method1(){
            
        }
     }
 </td>
 <td>
      This is Specifying to use the Interface1 Default Method

      interface Interface1 {
         default String method1(){
          return "Interface1::Method1";
         }
       }

      interface Interface2 {
       default String method1(){
          return "Interface2::Method1";
       }
     }
     class InterfaceImpl implements Interface1,Interface2{
        public String method1(){
            Interface1.super.method1();
        }
     }
 </td>
 </tr>
</table>

**Static Function:**

1.We can't **overwrite the static** method.

2.Main reason of Static method in interface is to define utility class.

3.For Calling Static Methods, we need to call InterfaceName.methodName().

Predefined Interfaces:

**i)Predicate Function:**
               It's a Predefined functional interface, with test(T t) method that validates a condition and returns a boolean response.
            
i)**test(T t)**//Abstract Method

ii)**negate()**//Default Method -Not Operation is performed

iii)**and()**//Default Method -And Operation is performed

iv)**or()**//Default Method -Or Operation is performed

Example1:

            Predicate<Integer> p=t->(t>10);
            p.test(11);//Expected result is true
            p.test(8);//Expected result is false

Example 2:

            Predicate<Employee> p=employee->(employee.getSalary()>10000);
            p.test(new Employee(1,11000));//Expected result is true
            p.test(new Employee(2,8000));//Expected result is false

Example 3:

            Predicate<String> p1=s->s.length()>0;
            Predicate<String> p2=s->s.charAt(0)=='K';
            m1(p1.and(p2),"Kishore");
            m1(p1.or(p2),"Kishore");
            m1(p1.negate(),"");

            public void m1(Predicate<String> p, String str){
              if(p.test(str)){
                System.out.println("str->"+str);  
              }   
            }  

**Function Interface:**
         It's a Predefined functional interface, with apply(T InputType,K OutputType) method that performs an operation and returns the response.

i)**apply(T inputType,K outputType)**//Abstract Method

ii)**andThen()**//Default Method -Joining 2 Functional Interfaces are performed in order

iii)**compose()**//Default Method -Joining 2 Functional Interfaces are performed in reverse order

iv)**identity()**//Static Method -Returns the same Value whatever is passed as Input

Example1:

            Function<Integer,Integer> p=t->(t+10);
            p.apply(11);//Expected result is 21
            p.apply(8);//Expected result is 19

Example 2:

            Function<Employee,Integer> p=employee->(employee.getSalary()+10000);
            Integer newSal=p.apply(new Employee(1,11000));//Expected result is 21000
            Integer secSal=p.apply(new Employee(2,8000));//Expected result is 18000

Example 3:

            Function<Integer> p1=i->(i+1);
            Function<Integer> p2=i->i*i;
            Integer result=(p1.andThen(p2)).apply(2);//Expected Result is 9
            Integer resul1=(p1.compose(p2)).apply(2);//Expected Result is 5
           
**Consumer Interface:**

 It's a Predefined functional interface, with accept(T InputType) method that performs an operation but doesn't return anything. 
          
  i)**accept(T inputType)**;//Abstract Method

  ii)**andThen()**//Default Method -Joining 2 Consumer Interfaces are performed in order
        

Example1:

            Consumer<Integer> p=t->System.out.println("Value Passed="+t);
            p.accept(11);//Expected result is "Value Passed=11"
            p.accept(8);//Expected result is "Value Passed=8"

Example 2:

            Consumer<Integer> p1=i->System.out.println("i=>"+i);
            Consumer<Integer> p2=j->System.out.println("j=>"+j);
            (p1.andThen(p2)).accept(2);//Expected Result is "i=>2 j=>2"


Converting Arrays to Stream:

      int arr[] = {1,2,3,4,5};
      Arrays.stream(arr).collect(Collectors.toUnmodifiableList());

Creating List with multiple items:

      List<String> arrList = Arrays.asList("One","Two","Three");

Collecting results from Streams:

      List<String> resultList = arrList.stream().filter(a->a.startsWith("One")).collect(Collectors.toUnmodifiableList());
      List<String> resultList = arrList.stream().filter(a->a.startsWith("One")).collect(Collectors.toList());

Matching Logics :

    These find() will return Optional , which can be incorporated with if..else

      String resultStr = arrList.stream().filter(a->a.startsWith("One")).findFirst().orElse(null);
      String resultStr = arrList.stream().filter("One"::equalsIgnoreCase).findAny().ifPresentOrElse(b->System.out.println("Yes->"),()->System.out.println("No"));

    The below Match() will return boolean, so the if...else condition needs to be written inside the Match().
    Also the below Match() functions will need to be written inside the filter()

      boolean result = secondArrList.stream().anyMatch("two"::equalsIgnoreCase);
      boolean result = secondArrList.stream().noneMatch("two"::equals);

The below example is using anyMatch() inside filter function 

`       List<String> resultList = arrList.stream().filter(a->secondArrList.stream().anyMatch(s->s.equalsIgnoreCase(a))).collect(Collectors.toList());`

Comparing 2 Stream functions using anyMatch :

      arrList.stream().filter(a->secondArrList.stream().anyMatch(s->s.equalsIgnoreCase(a))).findAny().ifPresentOrElse(b->S.O.P("Yes"),()->S.O.P("No"));