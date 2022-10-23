```golang
type Session interface {
    Open() (Channel, error)
    Accept() (Channel, error)
    Close() error
}

type Channel interface {
    ID() uint32
    Read(data []byte) (n int, err error)
    Write(data []byte) (n int, err error)
    CloseWrite() error
    Close() error 
}
```
