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