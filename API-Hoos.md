#`Hoos`

##Description

__Hoos__ in Dutch means _hose_ in English.  It can transform data and process an error, and send this value to `Hoos` and `Tuin`.

##Constructor

###`new Hoos(handler)`

It returns new instance of `Hoos`.  If you miss `new`, it returns new instance too.

####Arguments

  - `handler` is a `Function`, signature is `function handler(error, data, next)`.  This signature imitates Node.js's API.


##Methods

###`hoos.connect(target)`

It connect to target for sending data and raising an error.  Connected target should have `onData` method because this method is used by sending data and raising an error.

####Arguments

  - `target` is a target to connect.  It is a `Object` and should have `onData` method.

####Returns

It returns `target` for useful to connect chain, looks like `pomp.connect(hoos).connect(tuin)`.


###`hoos.onData(error, data)`

__It is internal api! So, you shouldn't call this method clearly.__

It is called internally by `pomp.send(data)`, `pomp.raise(error)` and so on.  It calls `handler` specified by constructor, and its result send to connected targets.

####Arguments

  - `error` is an error.  If it is `null` or `undefined`, it means not specified an `error`.
  - `data` is data.

####Returns

It dosen't returns, so its result is `undefined`.