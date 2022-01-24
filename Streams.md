1)List
2)Nested List
3)Map
4)Nested Map

**Create Operations:**
|Syntax|Usage|Example|
|------|------|------|
|arrList.stream()|Creating a list of Streams|List<String> arrList = Arrays.asList("One","Two","Three");<br>Stream<String> arrStream= **arrList.stream()**;|
|collect(Collectors.toList())|Creating a List|orderList.stream().collect(Collectors.toList())|
|Collectors.toUnmodifiableList()|Creating a Unmodifiable list| arrList.stream().filter(a->a.startsWith("One")).collect(Collectors.toUnmodifiableList());|
|collect(Collectors.toMap(keyMapper,valueMapper))|Creating a Map based on list fields|productsList.stream().collect(**Collectors.toMap(Product::getId,Product::getName)**);|
|collect(Collectors.toMap(keyMapper,Function.identity))|Creating a Map based on list Object against its own key - Function identity|productsList.stream().collect(**Collectors.toMap(Product::getId, Function.identity())**)|
|collect(Collectors.toMap(keyMapper,valueMapper))|i)Creating a Map based on list Object against its own key - Function identity<br> ii)As the key is populated from List,it can contain duplicate elements which can throw illegalStateException<br>iii)By default it creates HashMap<br> |productsList.stream().collect(**Collectors.toMap(Product::getId, Function.identity())**)|
|collect(Collectors.toMap(keyMapper,valueMapper,mergeFunction))|i)Creating a Map based on list Object against its own key - Function identity<br>ii)Merge function can be used to prevent duplicate keys and it overrides the duplicate and prevents illegalStateException<br>iii)By default it creates HashMap<br> |productsList.stream().collect(**Collectors.toMap(Product::getId, Function.identity(),(a,b)->a)**)|
|collect(Collectors.toMap(keyMapper,valueMapper,mergeFunction,ConcurrentHashMap::new))|i)Creating a custom Map based on the need , it can be TreeMap or ConcurrentHashMap|productsList.stream().collect(**Collectors.toMap(Product::getId, Function.identity(),(a,b)->a),ConcurrentHashMap::new**)|

**Update Operations:**
|Syntax|Usage|Example|
|------|------|------|
|map()|Updating the value in between stream|productsList.stream().**map**(p->p.setPrice(p.getPrice()*0.9)).collect(Collectors.toList());|
|mapToDouble()|Converting int value to Double<br>Similarly we have<br>&nbsp;&nbsp;&nbsp;&nbsp;i)mapToInt()<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)mapToLong()<br>|productList.stream().**mapToDouble**(p->p.getPrice()).collect(Collectors.toList())|
|flatMap()|i)It can be used in NestedStreams to flatten the list before performing read operations<br>ii)It should also be used before collecting it.|this.orderList.stream().<br>&nbsp;&nbsp;&nbsp;**.flatMap**(o->o.getProducts().stream())<br>&nbsp;&nbsp;&nbsp;.mapToDouble(p->p.getPrice())<br>&nbsp;&nbsp;&nbsp;.sum();|
|findAny()|Return optional if the element is present|arrList.stream().filter(a->(a==1)).map(a->a+1).**findAny()**.ifPresent(a->System.out.println(a))|
|findFirst()|Return optional if the first element is present||
|.findFirst().orElse()||String resultStr = arrList.stream().filter(a->a.startsWith("One")).**findFirst()**.orElse(null);|

**Read Operations:**
|Syntax|Usage|Example|
|------|------|------|
|min()|Find the minimum element in the list|productsList.stream().**min**(Comparator.comparing(Product::getPrice))|
|max()|Find the maximum element in the list|productsList.stream().**max(Comparator.comparing(Product::getPrice))**.ifPresent(p->S.O.P(p.getPrice()));|
|average()|It rerturns the average.<br>Its an terminal operator|orderList.stream().**average()**;|
|summaryStatistics()|It has all the statistics<br> such as Avg,Sum,Min,Max,|productsList.stream().**summaryStatistics()**;|
|sorted()|Element in Ascending sorted order|arrList.stream().**sorted()**.collect(Collectors.toList());|
|sorted(Comparator.reverseOrder())|Element in Descending order|arrList.stream().**sorted(Comparator.reverseOrder())**.collect(Collectors.toList());|
|sorted(Custom Comparator) object|Custom Sorting of any Object|arrList.stream()**.sorted(new Comparator<Employee>() {<br>&nbsp;&nbsp;&nbsp;&nbsp;@Override<br>&nbsp;&nbsp;&nbsp;&nbsp;public int compare(Employee o1, Employee o2) {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return e2.getSalary()-e1.getSalary();<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}<br>)**.collect(Collectors.toList());<br>|
|limit()|Limit the number of element in the list |productsList.stream().**limit(3)**.collect(Collectors.toList());|
|count()|Count the number of element in the list |productsList.stream().**count()**|
|anyMatch()|1)Returns boolean result if there is a matching element<br>2.Its used while filtering in innerstream|**Ex1:** orderList.stream().filter(o->o.getProducts().stream().**anyMatch**(p->p.getCategory().equalsIgnoreCase("Baby"))).collect(Collectors.toList())<br> **Ex2:** arrList.stream().filter(a->secondArrList.stream().**anyMatch**(s->s.equalsIgnoreCase(a))).findAny().ifPresentOrElse(b->S.O.P("Yes"),()->S.O.P("No"));<br>|
|noneMatch()|i)Returns boolean result if none matches<br> ii)Its used while filtering innerStream |boolean result = secondArrList.stream().**noneMatch**("two"::equals);|
|peek()|i)It works only Intermediate operation<br> ii)it wont work in Terminal end as we have forEach...|orderList.stream().**peek**(o->System.out.println(o.getId())).filter(o->o.getId()>0).collect(Collectors.toList());|
|forEach()|Its used at the terminal end to print the list|arrList.stream().**forEach**(a->System.out.println(a));|

**Delete Operations:**

|Syntax|Usage|Example|
|------|------|------|
|distinct()|Removing Duplicate Elements|arrList.stream().**distinct()**.collect(Collectors.toList());|
|filter()|i)Filtering the List based on specified condition<br>ii)More than 1 condition is present , then multiple filters needs to be added|productList.stream().**filter**(p->p.getCategory().equalsIgnoreCase("Books")).collect(Collectors.toList())|

**Optional Operations available for Terminal Operators:**

|Syntax|Usage|Example|
|------|------|------|
|min()|As if element list can be empty,its provided as optional |productsList.stream().**min(Comparator.comparing(Product::getPrice))**.ifPresent(p->S.O.P(p.getPrice()));|
|max()|As if element list can be empty,its provided as optional|productsList.stream().**max(Comparator.comparing(Product::getPrice))**.ifPresent(p->S.O.P(p.getPrice()));|
|average()|As if element list can be empty,its provided as optional|Refer above|
|findAny()|As chaunces of no element can be found|Refer above|
|findFirst()|As chaunces of element can be found|Refer above|

**Operations to Skip Optional:**

|Syntax|Usage|Example|
|------|------|------|
|ifPresent|It can be embedded with with any optional parameters|List<Integer> arrList =  Arrays.asList(1,2,3,4,5);<br>arrList.stream().mapToInt(a->a).min().**ifPresent**(a->System.out.println(a));<br>|
|ifPresentOrElse|This is present only from Java9|String resultStr = arrList.stream().filter("One"::equalsIgnoreCase).findAny().**ifPresentOrElse**(b->System.out.println("Yes->"),()->System.out.println("No"));|
|get()|This can be retrieved directly without checking ifPresent|productsList.stream().min(Comparator.comparing(Product::getPrice))**.get()**;|
|getAsDouble()|This can retrieve data in double format|arrList.stream().mapToInt(Integer::intValue).average()**.getAsDouble()**;|



