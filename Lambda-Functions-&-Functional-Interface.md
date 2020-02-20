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