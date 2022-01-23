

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

Avoiding Duplicate Elements:

       arrList.stream().distinct().collect(Collectors.toList());

Sorting:

       List<Integer> ascSortedList = arrList.stream().sorted().collect(Collectors.toList());//Default Ascending Sorting

       List<Integer> descSortedList = arrList.stream().sorted(Comparator.reverseOrder()).collect(Collectors.toList());

       List<Integer> customSortedList = arrList.stream().sorted(new Comparator<Employee>() {
            @Override
            public int compare(Employee o1, Employee o2) {
                return e2.getSalary()-e1.getSalary();
            }
        }).collect(Collectors.toList());// Custom Sorting

1)List
2)Nested List
3)Map
4)Nested Map

**Create Operations:**
|Syntax|Usage|Example|
|------|------|------|
|collect(Collectors.toList())|Creating a List|orderList.stream().collect(Collectors.toList())|
|collect(Collectors.toMap())|Creating a Map||


**Update Operations:**
|Syntax|Usage|Example|
|------|------|------|
|filter()|Filtering the List based on specified condition|productList.stream().filter(p->p.getCategory().equalsIgnoreCase("Books")).collect(Collectors.toList())|
|map()|Updating the value<br> in between streamii)mapToDouble()|productsList.stream().map(p->p.setPrice(p.getPrice()*0.9)).collect(Collectors.toList());|
|mapToDouble()|Converting int value to Double<br>Similarly we have<br>&nbsp;&nbsp;&nbsp;&nbsp;i)mapToInt()<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)mapToLong()<br>|productList.stream().mapToDouble(p->p.getPrice()).collect(Collectors.toList())|
|flatMap()|||

**Read Operations:**
|Syntax|Usage|Example|
|------|------|------|
|min()|Find the minimum element in the list|productsList.stream().min(Comparator.comparing(Product::getPrice))|
|max()|Find the maximum element in the list|productsList.stream().**max(Comparator.comparing(Product::getPrice))**.ifPresent(p->S.O.P(p.getPrice()));|
|average()|It rerturns the average.<br>Its an terminal operator|orderList.stream().average();|
|summaryStatistics()|It has all the statistics<br> such as Avg,Sum,Min,Max,|productsList.stream().summaryStatistics();|
|peek()|It works only in Intermediate Operation,<br> it wont work in Terminal end as we have forEach...|orderList.stream().peek(o->System.out.println(o.getId()));|


**Delete Operations:**

|Syntax|Usage|Example|
|------|------|------|
||||


**Optional Operations available for Terminal Operators:**

|Syntax|Usage|Example|
|------|------|------|
|min()|As if element list can be empty,its provided as optional |productsList.stream().**min(Comparator.comparing(Product::getPrice))**.ifPresent(p->S.O.P(p.getPrice()));|
|max()|As if element list can be empty,its provided as optional|productsList.stream().**max(Comparator.comparing(Product::getPrice))**.ifPresent(p->S.O.P(p.getPrice()));|
|average()|||
||||

**Operations to Skip Optional:**

|Syntax|Usage|Example|
|------|------|------|
|ifPresent|It can be embedded with with any optional parameters|List<Integer> arrList =  Arrays.asList(1,2,3,4,5);<br>arrList.stream().mapToInt(a->a).min().**ifPresent**(a->System.out.println(a));<br>|
|ifPresentOrElse|This is present only from Java9||
|get()|This can be retrieved directly without checking ifPresent|productsList.stream().min(Comparator.comparing(Product::getPrice))**.get()**;|




