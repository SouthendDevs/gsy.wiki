```
package main

import "github.com/pusher/pusher-http-go"
import "fmt"
import "time"

func main(){

  client := pusher.Client{
    AppId: "147794",
    Key: "93bbc2f887da44fb6b64",
    Secret: "44596489d116c2a63d9a",
  }

  data := map[string]string{
	"message": 	"trololololo",
	"moredata":  	"oops",}

  test := 10
  for test == 10 {
        
    client.Trigger("test_channel", "my_event", data)
    fmt.Printf("pushed?\n",test)
    time.Sleep(5000 * time.Millisecond)
  }
}
```

Don't forget to setup and compile the pusher go project