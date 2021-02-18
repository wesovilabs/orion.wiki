## Add a new action

### Steps

- Create a new folder for the action
```bash
mkdir actions/<action>
```
- Let's create the files in the <action> folder: `action.go` and `decoder.go`

**action.go**
It contains the definition for our action. This struct must implement interface [Action](https://github.com/wesovilabs/orion/blob/master/actions/action.go#L16). 

```go
type MyAction struct {
  *actions.Base
  name  string
  index hcl.Expression
  value hcl.Expression
}
``` 

**decoder.go** 
It must contain an implementation of the interface [Decoder](https://github.com/wesovilabs/orion/blob/master/actions/decoder.go#L9).

* Add a new entry for our Decoder in [decoders](https://github.com/wesovilabs/orion/blob/master/actions/register/decoder.go#L15-L23)
* Add a new entry for the new action [here](https://github.com/wesovilabs/orion/blob/master/actions/register/decoder.go#L25-L36)
* [Modify action `block`](https://github.com/wesovilabs/orion/blob/master/actions/register/decoder.go#L25-L36) to support the new action. 


### Complex actions. 

```hcl
action {
  attribute1 =""
  attribute2 =""
  block {
  
  }
   
}
```


In case of we need to create an action that is composed of attributes but also by subblocks, we will need to define new structs. To do this, we can have a look at the implementation of [action HTTP](https://github.com/wesovilabs/orion/tree/master/actions/http) that make uses of the internal directory. 






