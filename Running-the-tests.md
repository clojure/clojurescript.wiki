[Checkout the V8 project](http://code.google.com/p/v8/). Following the build instructions [here](https://developers.google.com/v8/build)

Set the V8_HOME environment variable to the path where d8 lives. You should now be able to run the tests from the ClojureScript source directory with:

```shell
./script/test
```

You can test against JavaScriptCore and SpiderMonkey by setting the JSC_HOME, and SPIDERMONKEY_HOME environment variables.

Besides the tests it's important to make sure that the Browser REPL hasn't accidentally been broken. Double-check using the sample found in the depository.