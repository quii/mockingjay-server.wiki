Mockingjay will obviously check easy things such as status codes, URLs and headers to see if they match. If you define you want a particular header and it doesn't come, then it will fail. What's more interesting is how response bodies are checked

## If it detects it should be JSON...

It uses [jsonequaliser](https://github.com/quii/jsonequaliser) to check compatibility. 

What this does is look for "evidence" that two JSON strings are compatible. If JSON A has a field called "name" which has a string value, then JSON B has to as well. 

It checks types and checks the whole structure it gets (i.e nested). For arrays, if JSON A has an array of 3 "things", then JSON B must have at least one element in an array with the same structure

## If it detects XML

The same as above, but it's not done yet! 