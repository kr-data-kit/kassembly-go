# kassembly-go

`KAssembly-CodeGen`으로 생성된 Go 바인딩 코드를 분리해 둔 패키지입니다.

## 설치

```bash
go get github.com/kr-data-kit/kassembly-go@latest
```

## 사용 예시

```go
package main

import (
	"context"
	"log"

	"github.com/kr-data-kit/kassembly-go/kassembly"
)

func main() {
	client := kassembly.NewClient("YOUR_API_KEY")
	resp, err := client.NewALLBILLBuilder().
		BillNo("2123836").
		PageSize(10).
		Fetch(context.Background())
	if err != nil {
		log.Fatal(err)
	}

	_ = resp
}
```

## 참고

- 이 저장소의 코드는 생성된 결과물입니다.
- 직접 수정하기보다 `KAssembly-CodeGen`에서 다시 생성하는 방식을 권장합니다.
- 실제 API 호출 로직은 별도 클라이언트 코드에서 연결해서 사용하면 됩니다.
