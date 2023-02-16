

N個の整数からなる空でない配列Aが与えられます。<br>
一意の番号は、配列Aで1回だけ発生する番号です。<br>
Aで最初の一意の番号を見つける必要があります。<br>
つまり、Aで最も低い位置にある一意の番号を見つけます。
```java
public class ArrayTest{
  public static Integer firstUnique(int ...arr){
    Set<Integer> input = new LinkedHashSet<>();
    Set<Integer> duplicates = new HashSet<>();
    for(int x : arr){
       if(!input.add(x)){
         duplicates.add(x);
       }
    }
    input.removeAll(duplicates);
    return input.isEmpty()? null : input.iterator().next();
  }
}
```