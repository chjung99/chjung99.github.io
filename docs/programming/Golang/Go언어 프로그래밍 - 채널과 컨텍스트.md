### Share Memory By Communicating

Go 언어에서는 다음과 같은 격언이 있습니다.

| Do not communicate by sharing memory; instead, share memory by communicating. [^1]

여러 고루틴이 동시에 동일한 메모리에 접근하게 되면 Race Condition 등의 동시성 문제가 발생하게 됩니다. 그래서 Go에서는 메모리를 동시에 공유하지 말고, communicating을 통해 메모리를 공유하라고 권장합니다.

여기서 말하는 고루틴이 communicate 하는 매체인 채널에 대해 알아보도록 하겠습니다.

### 채널

채널이란 고루틴 간 메시지를 전달할 때 사용하는 메시지 큐입니다. 메시지 큐에 메시지들은 차례대로 쌓이게 되고 메시지를 읽을 때는 맨 처음 온 메시지부터 차례대로 읽게 됩니다.

```go
var messages chan string = make(chan string)
// 채널 타입은 chan 키워드와 메시지 타입을 합쳐서 표현합니다.

messages <- "This is a message" // 채널에 데이터 넣기
var msg string = <- messages // 채널에서 데이터 빼기
```

[^1]: https://go.dev/blog/codelab-share

### 채널의 크기

일반적으로 채널을 생성하면 크기가 0인 채널이 만들어집니다. 크기가 0이라는 뜻은 채널에 들어온 데이터를 담아둘 곳이 없다는 것을 의미합니다.

이러한 경우, 데이터를 넣을 때 보관할 곳이 없기 때문에 데이터를 빼갈 때까지 대기하게 됩니다.

```go
ch := make(chan int) // 크기 0인 채널 생성

ch <- 9 // main() 함수 실행이 여기서 멈춤
fmt.Println("Never print")
```

어떤 고루틴도 데이터를 빼가지 않기 때문에 `fmt.Println("Never print")`은 실행되지 않고 모든 고루틴이 영원히 대기하게 됩니다. 따라서 deadlock 메시지를 출력하고 프로그램이 강제 종료됩니다.

버퍼를 가진 채널의 경우 버퍼 크기 만큼 데이터를 보관할 수 있고, 버퍼가 다 차면 버퍼가 없을 때와 마찬가지로 보관함에 빈자리가 생길 때까지 대기합니다.

```go
var chan string messages = make(chan string, 2) // 버퍼 크기가 2인 채널 생성
```

### 채널 닫기

이번에는 고루틴에서 데이터를 계속 기다리면서 데이터가 들어오면 작업을 수행하는 예제를 살펴보겠습니다.

```go

package main

import (
	"fmt"
	"sync"
	"time"
)

func square(wg *sync.WaitGroup, ch chan int) {
	for n := range ch {
		fmt.Printf("Square: %d\n", n*n)
		time.Sleep(time.Second)
	}
	wg.Done()
}

func main() {
	var wg sync.WaitGroup
	ch := make(chan int)

	wg.Add(1)
	go square(&wg, ch)

	for i := 0; i < 10; i++ {
		ch <- i * 2
	}
    // close(ch) 추가 필요
	wg.Wait()
}
```

`square` 함수에서 `for n := range ch` 구문을 통해 채널 `ch`에서 오는 메세지를 계속 대기하게 됩니다.

`main` 함수에서 10번 `ch <- i * 2` 데이터를 넣어줄 때까지는 함수 동작을 하다가 그 이후엔 데이터가 들어오지 않으므로 deadlock 상태에 빠지게 됩니다.

이때 `close(ch)`을 통해 채널을 닫아주면 `square` 함수에서 for문을 종료해서 프로그램이 정상 종료될 수 있습니다.

!!! warning
    이렇게 채널을 제때 닫아주지 않아서 고루틴에서 데이터를 기다리며 무한 대기하는 경우를 좀비 루틴 또는 고루틴 릭(leak)이라고 합니다. 아무리 경량 스레드라고 해도 고루틴 또한 메모리와 성능을 차지하기 때문에 이런 좀비 루틴이 많아지면 프로그램 자원을 소모하게 되고 프로그램이 느려지거나 메모리 부족으로 강제 종료될 수 있습니다.


### select 문

채널에서 데이터가 들어오기를 대기하는 상황에서 다른 작업을 하거나, 아니면 여러 채널을 동시에 대기하고 싶을 때 `select` 문을 사용해서 대기할 수 있습니다.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func square(wg *sync.WaitGroup, ch chan int, quit chan bool) {
	for {
		select { // ch와 quit 양쪽을 모두 기다림
		case n := <-ch:
			fmt.Printf("Square: %d\n", n*n)
			time.Sleep(time.Second)
		case <-quit:
			wg.Done()
			return
		}
	}
}

func main() {
	var wg sync.WaitGroup
	ch := make(chan int)
	quit := make(chan bool) // 종료 채널

	wg.Add(1)
	go square(&wg, ch, quit)
	for i := 0; i < 10; i++ {
		ch <- i * 2
	}

	quit <- true
	wg.Wait()
}
```


### 채널로 생산자 소비자 패턴 구현하기

고루틴에서 동시성 문제 해결을 할 떄 뮤텍스를 사용하지 않는 방법 중 첫 번째 방법은 영역을 나누는 방법이 있었고, 두 번째 방법인 채널을 이용해서 역할을 나누는 방법을 알아보겠습니다.

예를 들어 자동차 공장에서 자동차를 차체 생산 -> 바퀴 설치 -> 도색 -> 완성 단계를 거쳐 생산한다고 가정해봅시다. 각 공정에 1초가 걸린다고 보면 자동차 한 대를 만드는 데 3초가 걸릴 겁니다.

그런데 3명이 공정 하나씩을 맡아 처리하면 첫 차 생산에만 3초가 걸리고 그 뒤론 1초마다 하나씩 생산할 수 있습니다. 이것을 컨베이어 벨트 시스템 이라고 합니다.

![4.0](4.0.image.png)

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Car struct {
	Body  string
	Tire  string
	Color string
}

var wg sync.WaitGroup
var startTime = time.Now()

func main() {
	tireCh := make(chan *Car)
	paintCh := make(chan *Car)

	fmt.Printf("Start Factory\n")

	wg.Add(3)
	go MakeBody(tireCh)
	go InstallTire(tireCh, paintCh)
	go PaintCar(paintCh)

	wg.Wait()
	fmt.Println("Close the factory")
}

func MakeBody(tireCh chan *Car) {
	tick := time.Tick(time.Second)
	after := time.After(10 * time.Second)
	for {
		select {
		case <-tick:
			car := &Car{}
			car.Body = "Sports car"
			tireCh <- car
		case <-after:
			close(tireCh)
			wg.Done()
			return
		}
	}
}

func InstallTire(tireCh, paintCh chan *Car) {
	for car := range tireCh {
		time.Sleep(time.Second)
		car.Tire = "Winter tire"
		paintCh <- car
	}
	wg.Done()
	close(paintCh)
}

func PaintCar(paintCh chan *Car) {
	for car := range paintCh {
		time.Sleep(time.Second)
		car.Color = "Red"
		duration := time.Now().Sub(startTime)
		fmt.Printf("%.2f Complete Car: %s %s %s\n", duration.Seconds(),
			car.Body, car.Tire, car.Color)
	}
	wg.Done()
}
```


결과를 보면 첫 차만 3초가 경과됐고 그 뒤론 1초 간격으로 차가 완성됩니다. 이렇게 채널을 이용해서 역할을 나누면 고루틴 하나를 사용할 때보다 더 빠르게 작업을 완료할 수 있고, 뮤텍스도 필요 없습니다.

이와 같이 한쪽에서 데이터를 생성해서 넣어주면 다른 쪽에서 생성된 데이터를 빼서 사용하는 방식을 생산자 소비자 패턴이라고 합니다. 이번 예제에서는 `MakeBody()` 고루틴이 생산자, `InstallTire()` 고루틴은 소비자입니다. 또한 `InstallTire()`는 `PaintCar()` 고루틴에 대해서는 생산자가 되는 구조입니다.


### 컨텍스트 사용하기

컨텍스트는 고루틴에 작업을 요청할 때 작업 취소나 작업 시간 등을 설정할 수 있는 작업 명세서 역할을 합니다. 채널과 컨텍스트를 사용해 특정 데이터를 전달하거나 특정 시간동안만 작업을 요청하거나 작업 도중에 취소를 요청할 수 있습니다.

Go의 `context`(`context.Context`)는 **여러 고루틴에 "이제 그만하라"는 취소 신호, 마감 시간, 요청 단위 정보를 전달하는 도구**입니다. 앞에서 본 컨베이어 벨트 예로 들면, 공장장이 "주문이 취소됐으니 모든 라인을 멈추세요!"라고 한 번에 알리는 방송 시스템과 같습니다.

#### 왜 필요한가

웹 서버에서 요청 하나를 처리할 때 DB 조회, 외부 API 호출 같은 작업을 고루틴 여러 개로 나눠 돌린다고 해 봅시다. 그런데 사용자가 중간에 브라우저를 닫으면 어떻게 될까요? 결과를 받을 사람이 없는데도 고루틴들은 계속 일하면서 자원을 낭비합니다. 고루틴은 밖에서 강제로 멈출 수 없으므로 **스스로 그만둘 수 있게 신호를 받는 방법**이 필요합니다. 그것이 바로 context입니다.

#### 하는 일 세 가지

1. **취소 전달**: `cancel()`을 호출하면 그 context를 받은 모든 고루틴에 신호가 전달됩니다.
2. **타임아웃·마감 시간**: "3초 안에 끝나지 않으면 포기"를 자동으로 처리합니다.
3. **요청 범위 값 전달**: 요청 ID나 인증 정보처럼 요청 하나에 딸린 값을 함수들에 넘겨줍니다. (남용하면 안 되며, 꼭 필요한 메타데이터만 넣습니다.)

#### 기본 사용법

```go
func worker(ctx context.Context, id int) {
    for {
        select {
        case <-ctx.Done(): // 취소 신호가 오면
            fmt.Println("작업자", id, "중단:", ctx.Err())
            return
        default:
            fmt.Println("작업자", id, "일하는 중")
            time.Sleep(500 * time.Millisecond)
        }
    }
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel() // 자원 정리를 위해 항상 호출

    for i := 1; i <= 3; i++ {
        go worker(ctx, i)
    }

    time.Sleep(3 * time.Second)
}
```

2초가 지나면 세 작업자가 모두 `context deadline exceeded`를 출력하며 멈춥니다.

#### 앞에서 배운 채널과의 관계

`ctx.Done()`은 사실 **채널**을 돌려줍니다. 취소되면 이 채널이 `close`됩니다. 앞에서 "`close(done)`은 기다리는 쪽이 여럿이어도 한 번에 모두 깨운다"고 했습니다. context는 바로 그 패턴을 표준화한 것입니다. 그래서 `select`로 다른 채널과 함께 기다릴 수 있습니다.

```go
select {
case job := <-jobs:
    process(job)
case <-ctx.Done():
    return // 취소되면 대기하다가도 바로 빠져나옴
}
```

#### 트리 구조로 퍼집니다

context는 부모에서 자식을 만들어 가며 사용하고, **부모가 취소되면 자식도 모두 취소됩니다.**

```
Background
 └─ 요청 ctx (사용자가 연결을 끊으면 취소)
     ├─ DB 조회 ctx (1초 타임아웃)
     └─ API 호출 ctx (2초 타임아웃)
```

사용자가 연결을 끊으면 요청 ctx가 취소되고, 그 아래의 DB 조회와 API 호출도 한꺼번에 멈춥니다. 실제로 `http.Request`에는 이미 `r.Context()`가 들어 있고, `database/sql`, `net/http` 같은 표준 라이브러리 함수들도 context를 받습니다.

#### 관례

- 함수의 **첫 번째 인자**로 `ctx context.Context`를 받습니다.
- 구조체 필드에 저장하지 않고 매번 인자로 넘깁니다.
- `WithCancel`, `WithTimeout`으로 만들었다면 `defer cancel()`을 반드시 호출합니다.
- 시작점에서는 `context.Background()`를 사용합니다.

정리하면, WaitGroup이 "다 끝날 때까지 기다리기"를 담당한다면 context는 "이제 그만하기"를 담당합니다. 둘을 함께 사용하면 고루틴을 시작하고, 멈추고, 끝나기를 기다리는 흐름을 깔끔하게 관리할 수 있습니다.