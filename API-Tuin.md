#`Tuin`

##Description

__Tuin__ in Dutch means _Garden_ in English.  It is an end-point of sent data, so it has no potential to send and transform data.

##Constructor

###`new Tuin(handler)`

It returns new instance of `Tuin`.  If you miss `new`, it returns new instance too.

###Arguments

  - `handler` is a `Function`, signature is `function handler(error, data, next)`. This signature imitates Node.js's API.


##Methods

###`tuin.onData(error, data)`

__It is internal api! So, you shouldn't call this method clearly.__

It is called internally by `pomp.send(data)`, `pomp.raise(error)` and so on.  It calls `handler` specified by constructor.

####Arguments

  - `error` is an error. If it is `null` or `undefined`, it means not specified an error.
  - `data` is data.

####Returns

It dosen't returns, so its result is `undefined`.