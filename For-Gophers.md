Mockingjay is written in Go and this means you can use the mockingjay code to create fake servers without having to fire off a separate service, which simplifies your builds a little bit. 

Just import "github.com/quii/mockingjay-server/mockingjay" and then you can create http servers from YAML. 

Both [mockingjay](https://godoc.org/github.com/quii/mockingjay-server/mockingjay) and the [monkey](https://godoc.org/github.com/quii/mockingjay-server/monkey) are separate packages, so you might find them useful in your own projects. I have made the effort to make the Godocs nice et al. 

But obviously I appreciate pull requests to make it all much better!