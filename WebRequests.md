<p align="center" style="align: center; text-align: center">
<img align="center" alt="SkJson" width="40%" src="https://skjson.xyz/imgs/skjson/banner.png">
</p>

<h1 align="center">Pages - WebRequests</h1>

>What are and how do webRequests work in `SkJson` how can I use them, what is possible and what methods work

## WebRequest
> We can specify the Body and Header for a given web request, we can also choose between `asynchronous` processing and `synchronous` processing.
> ### 1. Async & Wait
> * Allows to run `asynchronous` run, i.e. the web request will be executed in the background, but the result will be available almost immediately. Inside the section `execute a new GET request to "https://dummyjson.com/products/2" and save it to {_data}` we will perform the pairing the response content will be saved to `{_content}`, of course we can pair multiple response values not only content, there are `content, status code, url, headers`\
**Recommended** for getting data from the website.
>
> ```applescript
> make new GET request to "https://dummyjson.com/products/2" and store it in {_data}:
>     content: {_content}
> execute {_data} and wait
> send {_content}
> ```
> ### 2. Async
> * Allows us to run an `asynchronous` request to the web and again this request will be run in the background but the difference is that the data from this request will not be available immediately but will be available only when the request is completed.As in the previous example in the `save` section we will perform the pairing the response content will be saved to `{-content}` and others values what we describe before. However, here we have a change. Let's take a look at it. In addition we have `save incorrect response (boolean)`, `lenient (boolean)`, `headers (string|json)`, `content (string|json)`.
if it is not in the `save` section it means that it is the data we set for `request`, i.e. what we want to send to the given `URL`, also `save incorect response` allows us to store also corrupted json or response that is not json type at all, for example `HTML, YML` and so on. Last but not least, `lenient` allows us to automatically fix corrupted json either in the `save` section and the `content` value or in our `content` for the request
> 
> ```applescript
> on script load:
>     async make POST request to "https://dummyjson.com/carts/add":
>         headers: "Content-Type: application/json"
>         content: json from text "{userId: 1, products: [{id: 1, quantity: 1}, {id: 50, > quantity: 2}]}"
>         save incorrect response: true
>         lenient: true
>         save:
>             content: {-content}
>             headers: {-header}
>             status code: {-code}
>             url: {-url}
> ```
>
> ### 3. Sync
> * It is exactly the same as [2.Asynch](#2-async), the only difference is that the whole server waits for a response from the server, so recommended only for low latency web servers up to 30ms max, or also only when you really know you need synchronous\
>.
>

## WebHooks / Discord Hooks