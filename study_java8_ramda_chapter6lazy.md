# eager vs lazy
eager : 코드가 호출되는 순간 실행, 전통적인 방식, 이해하기 쉬움

lazy : 코드가 호출되는 순간이 아닌 해당 코드가 필요한 순간에 수행되는 방식(ex, 코드가 특정 VO의 변수에 접근할 때, 해당 VO가  DB와 매핑되어 있다면 접근하는 순간 DB에서 데이터를 호출하게 됨), 필요할 때 까지 수행이 안되기 때문에 성능상 이점이 있을 수 있다, 이해 혹은 디버깅이 힘들 수 있다.

# lazy 객체생성

````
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

하지만 a(param)||b(parma) 형태의 논리연산을 할 때 a와 b메서드는 인자 param에 대한 코드를 eager하게 수행함

즉, a(param)이 true일 때, b(param)의 리턴값을 평가하지는 않지만, 리턴값을 산출하기 위한 코드는 이미 수행되었음을 의미한다.

따라서, 함수형 프로그래밍을 통해 b(param)에 대한 결과값이 필요없다면 b메서드도 수행되지 않도록 함, 이것이 함수형 프로그래밍을 이용한 lazy evaluation이다.

