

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