# eager vs lazy
eager : 코드가 호출되는 순간 실행, 전통적인 방식, 이해하기 쉬움

lazy : 코드가 호출되는 순간이 아닌 해당 코드가 필요한 순간에 수행되는 방식(ex, 코드가 특정 VO의 변수에 접근할 때, 해당 VO가  DB와 매핑되어 있다면 접근하는 순간 DB에서 데이터를 호출하게 됨), 필요할 때 까지 수행이 안되기 때문에 성능상 이점이 있을 수 있다, 이해 혹은 디버깅이 힘들 수 있다.

# lazy 객체생성

````JAVA
public class Holder {

    //1. 객체를 supplier 함수로 선언하여 생성에 대한 것을 함수로 위임한다.
    private Supplier<Heavy> heavy  = () -> createAndCacheHeavy();

    public Holder(){
        System.out.println("Holder created");
    }

    //객체를 supplier에서 꺼내오는 부분
    public Heavy getHeavy(){
        return heavy.get();

    }

    //2. 실제 인스턴스를 만드는 메소드
    private synchronized Heavy createAndCacheHeavy(){
        //굳이 가독성을 해치면서까지 메소드안에 선언할 필요가 있었나 생각이 듬
        //supplier 함수를 재정의하는 부분
        class HeavyFactory implements Supplier<Heavy>{
            private final Heavy heavyInstance = new Heavy();
            public Heavy get(){return heavyInstance;}

        }

        //createAndCacheHeavy 부분의 실제 시작부분이라고 생각하면 됨
        //멤버변수로 선언된 heavy라는 함수가 heavyfactory를 객체로 생성하는 것인지 체크
        //객체로 생성하기 전이라면 객체를 생성한다.
        //즉, 객체를 생성하는 이부분이 synchronized되는 것임
        //따라서 객체생성이 lazye된다는 내용은 supplier로 선언된 heavy의 객체에 접근하는 순간
        //생성됨을 의미한다.
        if(!HeavyFactory.class.isInstance(heavy)){
            heavy = new HeavyFactory();
        }
        return heavy.get();
    }
}
````
# lazy evaluation

java를 비롯한 거의 대부분의 언어는 short-circuit이 이미 구현되어 있음

short-circuit이란, 논리연산 - a||b - 시, a가 이미 true라면 b를 평가하지 않는다는 것을 의미함

하지만 a(param)||b(param) 형태의 논리연산을 할 때 a와 b메서드는 인자 param에 대한 코드를 eager하게 수행함

즉, a(param)이 true일 때, b(param)의 리턴값을 평가하지는 않지만, 리턴값을 산출하기 위한 코드는 이미 수행되었음을 의미한다.

따라서, 함수형 프로그래밍을 통해 b(param)에 대한 결과값이 필요없다면 b메서드도 수행되지 않도록 함, 이것이 함수형 프로그래밍을 이용한 lazy evaluation이다.

# 스트림 레이지

스트림 연산의 레이지는 두가지를 의미한다.

첫째, 종단연산이 만족되면 스트림의 끝까지 연산하지 않는다.

둘째, 종단연산이 수행되기 전까지 중간연산을 최소한만 수행된다.

````JAVA
package com.study.java.ramda.chapther6;

import java.util.Arrays;
import java.util.List;

/**
 * Created by dsboo on 16. 10. 8.
 */
public class LazyStreams {

    private static int length(final String name){
        System.out.println("getter length for " + name);
        return name.length();
    }

    private static String toUpper(final String name){
        System.out.println("converting to uppercase " + name);
        return name.toUpperCase();
    }

    public static void main(String[] args){
        List<String> names = Arrays.asList("Brad", "Kate", "Boo", "Jack", "MON");

        //길이가 3인 스트링을 찾아 종단연산인 findFirst를 만족하면 Boo 이하의 데이터에 대해서는 코드가 수행되지 않는다.
        //앞의 정의의 첫번째에 해당한다.
        final String firstNameWith3Letters = names.stream().filter(name -> length(name) == 3)
                .map(name -> toUpper(name))
                .findFirst()
                .get();

        System.out.println(firstNameWith3Letters);

        //아래의 코드에서는 종단연산인 findFirst()가 불리기 전까지 filter와 map연산이 수행되지 않는다.
        //앞의 정의의 두번째에 해당한다.
        Stream<String> stream= names.stream().filter(name -> length(name) == 3)
                .map(name -> toUpper(name));

        System.out.println("Bulla Bulla");

        final String firstNameWith3Letters = stream.findFirst().get();
    }
}
```` 
# 무한스트림

무한스트림이란 뜻은 결국 끝나는 지점이 정의되어 있지 않는 수열을 의미한다.

컴퓨터에서는 끝나지 않는 수열을 계산하기 위해서는 처음부터 계산해서 계속 생성하는 방법이 있을 것이다.

하지만 무한을 리턴 받는 것은 불가능하다 - 무한하게 받는다면 받는 것보다는 무한루프를 돌면서 계산하는 기계가 나을 수도 있겠다.... -, 따라서 무한스트림에서 개발자 혹은 프로세스가 필요로 하는 특정 부분을 받음으로써 해결한다.

여기서 lazy하다는 것은 필요한 부분을 명시함으로써 처음부터 계산을 하지 않아도 되는 것을 의미한다.

그 얘기다.

````JAVA
package com.study.java.ramda.chapther6;

/**
 * Created by dsboo on 16. 10. 8.
 */
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;
import java.util.stream.Collectors;

public class Primes {

    public static boolean isPrime(final int number) {
        return number > 1 &&
                IntStream.rangeClosed(2, (int) Math.sqrt(number))
                        .noneMatch(divisor -> number % divisor == 0);
    }

    //소수를 구하기 위해 꼬리재귀호출하는 메소드이다.
    private static int primeAfter(final int number) {
        if(isPrime(number + 1))
            return number + 1;
        else
            return primeAfter(number + 1); // 꼬리재귀
    }

    // 특정부분을 seed넘버(fromNumber)와 갯수로 정의한다.
    public static List<Integer> primes(final int fromNumber, final int count) {
        return Stream.iterate(primeAfter(fromNumber - 1), Primes::primeAfter)
                .limit(count)
                .collect(Collectors.<Integer>toList());
    }
    //...

    public static void main(final String[] args) {
        System.out.println("10 primes from 1: " + primes(1, 10));

        System.out.println("5 primes from 100: " + primes(100, 5));
    }

}
````