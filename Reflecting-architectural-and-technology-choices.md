# Golang

## Concurrency

### Goroutines

Although the application does not leverage much concurrent tasks, when needed Go provided the required tooling to make concurrency easy.
To start a concurrent task one just needs to prepend the keyword `go` to a function call which starts a so-called goroutine. This makes it very easy and readable to perform concurrent actions. 

### Channels

Besides that, Go brings the concept of channels which can be used to communicate between goroutines. Writing to a channel is done with the `->` operator and is non-blocking, reading is done with the `<-` operator and is blocking. This came in really handy with the publisher subscriber pattern. 

### The `sync` package

The `sync` package is part of the Go standard library and provides simple and easy to use functionality for handling concurrency. Most notably, it provides mutexes to lock data from being modified concurrently.

Another handy functionality it brings is the `sync.Once` struct which through the use of its `Do` method ensures that a certain action is only done once through the lifecycle of the initialized struct. 

## Memory management

Having memory management through a garbage collector in a low level language makes it harder to screw up. Especially as we haven't dealt with manual memory management that much before, it was a relief that this is not a thing to worry about. However, the Go garbage collector has its drawbacks. One being the fact that it obviously makes the executable larger.

## Compiled language

In comparison to Java which is run through the Java Virtual Machine and JavaScript which is interpreted by various engines, Go is compiled into a native binary.

On one hand this provides us with more direct system access than the aforementioned languages provide. However, interacting with C libraries still needs a binding layer in between (see the use of [pam](https://github.com/msteinert/pam) by Mike Steinert in this project). 

On the other hand this confronted us with problems we didn't have before using other higher-level languages. For instance, concurrent for loops can potentially lock up your entire system when done incorrectly. This isn't the case for Java because the JVM would crash the application before this happens and in case of JavaScript, the engine would probably die before the system locks up.

### Large binaries

A drawback of Go in respect of binary size is that its compiler is designed to statically link the entire runtime (see: [Go Documentation](https://go.dev/doc/faq#Why_is_my_trivial_program_such_a_large_binary)). This leads to our application being ~22MB in size when compiler flags are not modified. However, with adding the ldflags "-w" and "-s" this can be reduces to ~13MB. 

Further size improvements can be made through UPX which compresses the binary. However, this leads to the binary potentially being flagged by anti-malware software. Also, when compressed, a binary is loaded into memory as a whole while only needed parts are loaded in uncompressed binaries.

## Testing

Go provides a powerful but simple testing framework in its standard library. Tests can be run through the `go test` command which also provides neat tools like coverage checking. 

### `testing.T`

A Go test needs to be getting a `testing.T` struct as parameter. The `testing.T` has several methods that make it possible to control the tests result and how it is run. The Fail method marks the test as failed and continues its execution, while FailNow cancels the test immediately. However, it does not stop goroutines and other tests are still run. The Error method logs a message before calling Fail and the Fatal method does the same but calls FailNow. 

Parameterized testing is possible through table driven tests and the Run method which can run a test function under a given name and combined with a for-loop starts 

### `testing.M`

The testing.M stuct can be used to configure the tests of an entire package before any of them are run. 

### Considerations

The Go testing framework certainly is pretty bare bones but also very powerful and mighty. Due to the tests being located in the same package as the code, all variables are visible to the tests. This means, other than in object oriented programming languages like Java, where fields are protected through access modifiers even against access from tests, in Go we can access any variable inside the package. This means, that it is easier to structure code for convenient testing.

While the methods for testing are certainly enough, there are no methods to test for equality. All this testing needs to be done by hand which can be pretty tedious. Therefore, this project uses testify, a small library that provides assert functions like Java's JUnit.

What about mocking? Mocking isn't really a thing you need to do in Go. Simply implement the interface with your own testing implementation as seen in the tests for the logging wrapper and you're good to go.

All in all, testing in Go has been as good as with any other language I did it in before. However, the way errors are handled in Go certainly made it easier to not miss something. And the best thing is, that all this can be done with just the standard library.

## Network stack

A reason for which we chose Go for our backend is its enormous network stack. It is very easy to setup a working http server within minutes. But it also provides a huge flexibility due to the concept of HandlerFunc, a type that's just a function that accepts a HTTP request and a writer to write its answer to. Using this concept it is very easy to implement routers or middlewares yourself.

But besides HTTP, the `net` package which essentially contains the complete network stack of Go provides many tools for other protocol such as tcp, udp, tls, smtp, ip and rpc. However, there is a supplementary package called x/net that is an extension to the standard library. It additionally provides support for HTTP/2, websocket, dns, icmp and webdav.

This powerful network stack allowed us to almost exclusively use the built-in functionality to do http, websocket and rpc connections in our project. Solely for the purpose of WebSocket Upgrades and CORS we needed additional libraries.

## When to use and when not to use Go?

Go is a fascinating language when searching for a middle ground between low level APIs and higher level language features. Go doesn't provide much syntactical sugar. However, most ideas implemented in Go make for an excellent programming experience.

However, Go - as no programming language is or ever will be - isn't a tool for any purpose. Go shines when it comes to its great network stack and handling concurrency. 

However, the lack of functional programming aspects and the mapreduce concept make manipulation of data oftentimes tedious and harder than it could be. When dealing with lots of data, rust or python might be a better choice. 

It also does not shine when it comes to quick and dirty approaches. Most built-in functionality it provides is crude and rudimentary by design, so that the user (i.e. programmer) can adjust it to its needs. This means that most things won't work for a project out of the box but need to be combined with own solutions, wrappers and ideas. While this flexibility brings great advantages in long term projects where things like logging and networking can be tailored to the needs of the application, when doing a quick project, a interpreted/scripting language like python, javascript or even bash would do a better job. 

tl;dr - Use Go with network-related stuff, highly concurrent applications, microservices or general backend tasks. Stay away from it when it comes to easy handling of data, quick and dirty projects and frontend tasks.  

# Configuration libraries

The most popular library for configuring a Go application seems to be [viper](https://github.com/spf13/viper). However, due to it's abundant feature set it is quite a big dependency. 

That's the reason, I switched to [koanf](https://github.com/knadh/koanf) which provides the possibility to import configuration providers (i.e. different ways to configure your application) as needed which makes it way more lightweight compared to viper. 

It also allows to easily combine multiple sources for configuration by just loading them into the same config object. 



 