# Examples

## Tweet a text

```go
package main

import (
	"fmt"
	"log"

	twitter "github.com/utahta/go-twitter"
)

func main() {
	twitter.SetConsumerCredentials("CONSUMER_KEY", "CONSUMER_SECRET")
	api, err := twitter.New("ACCESS_TOKEN", "ACCESS_TOKEN_SECRET")
	if err != nil {
		log.Fatal(err)
	}

	res, err := api.Tweet("this is a test", nil)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("%#v\n", res)
}
```

## Tweet images

```go
package main

import (
	"fmt"
	"log"

	twitter "github.com/utahta/go-twitter"
)

func main() {
	twitter.SetConsumerCredentials("CONSUMER_KEY", "CONSUMER_SECRET")
	api, err := twitter.New("ACCESS_TOKEN", "ACCESS_TOKEN_SECRET")
	if err != nil {
		log.Fatal(err)
	}

	urlStrs := []string{
		"https://example.com/xxxxxxx.jpg",
	}
	res, err := api.TweetImageURLs("This is a test", urlsStr, nil)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("%#v\n", res)
}
```

```go
package main

import (
	"fmt"
	"io"
	"log"
	"os"

	twitter "github.com/utahta/go-twitter"
)

func main() {
	twitter.SetConsumerCredentials("CONSUMER_KEY", "CONSUMER_SECRET")
	api, err := twitter.New("ACCESS_TOKEN", "ACCESS_TOKEN_SECRET")
	if err != nil {
		log.Fatal(err)
	}

	f, err := os.Open("./a.jpg")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()

	res, err := api.TweetImages("This is a test", []io.Reader{f}, nil)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("%#v\n", res)
}
```