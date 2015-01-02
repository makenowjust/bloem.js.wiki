##`Pomp`

##Description

__Pomp__ in Dutch means _pump_ in English.  It can send data, raise an error to `Hoos` and `Tuin`.

##Constructor

###`new Pomp()`

It returns new instance of `Pomp`.  If you miss `new`, it return new instance too.

##Methods

###`pomp.send(data)`

It sends `data` to connected hoos and tuin.  It sends in asynchronous, so it is non-blocking.  Real sending is after a tick.  If you need blocking api, you can use `pomp.sendSync(data)`.

####Arguments

  - `data` is data to send.

####Returns

It returns itself for useful to method chain.


###`pomp.raise(error)`

It raises an `error` to connected hoos and tuin.  It raises in asynchronous, so it is non-blocking.  Real raising is after a tick.  If you need blocking api, you can use `pomp.raiseSync(error)`.

####Arguments

  - `error` is an error to raise.

####Returns

It returns itself for useful to method chain.


###`pomp.sendSync(data)`

It sends `data` to connected hoos and tuin.  It sends in synchronous, so it is blocking.

####Arguments

  - `data` is data to send.

####Returns

It returns itself for useful to method chain.


###`pomp.raiseSync(data)`

It raises an `error` to connected hoos and tuin.  It raises in synchronous, so it is blocking.

####Arguments

  - `data` is an error to raise.

####Returns

It returns itself for useful to method chain.


###`pomp.sendAndRaise(data, error)`

It sends data and raises an error to connected hoos and tuin.  It is a non-blocking api.  It is called by `pomp.send(data)` and `pomp.raise(data)` internally.

####Arguments

  - `data` is data to send.
  - `error` is an error to raise.

####Returns

It returns itself for useful to method chain.


###`pomp.sendAndRaiseSync(data, error)`

It sends data and raises an error to connected hoos and tuin.  It is a blocking api.  It is called by `pomp.sendSync(data)` and `pomp.raiseSync(error)` internally.

####Arguments

  - `data` is data to send.
  - `error` is an error to raise.

####Returns

It returns itself for useful to method chain.


###`pomp.connect(target)`

It connect to target for sending data and raising an error.  Connected target should have `onData` method because this method is used by sending data and raising an error.

####Arguments

  - `target` is a target to connect.  It is a `Object` and should have `onData` method.

####Returns

It returns `target` for useful to connect chain, looks like `pomp.connect(hoos).connect(tuin)`.