<p align="center" style="align: center; text-align: center">
<img align="center" alt="SkJson" width="40%" src="https://skjson.xyz/imgs/skjson/banner.png">
</p>

<h1 align="center">Pages - Introduction</h1>


## Introduction
### What is Json?
> JavaScript Object Notation (JSON) is a computer platform-independent way of writing data (data format) for transferring data that can be organized in arrays or aggregated in objects. The input is any data structure (a number, a string, a boolean, an object or an array composed of them), the output is always a string. There is no theoretical limit to the complexity of the input variable hierarchy.
JSON can hold arrays of values (both unindexed and indexed, the so-called hash), objects (as arrays of index:value pairs) and individual values, which can be strings, numbers (integers and floating point) and special values true, false and null. Field indices in an object are notated as strings; strings are enclosed in quotes and escaped using a backslash. There can be arbitrary whitespace between elements and values, which does not change the result. JSON as a format does not address text encoding, but the default encoding is UTF-8.\
> Default Example of Json
> ```json
> {
>   "0": 1,
>    "1": -2,
>    "2": 3.333,
>    "3": 4.0e+17,
>    "4": "abc",
>    "5": "\u00e1\n",
>    "6": null,
>    "7": [
>        2.1,
>        2.2,
>        [
>            "2.2.1"
>        ]
>    ],
>    "8": false,
>    "9": true,
>    "10": "",
>    "key": "value",
>    "abc\"def": []
>}
>```
### What is SkJson and why was it created?
> SkJson is a tool for [Skript](https://github.com/SkriptLang/Skript/releases) which allows us to process any `json` or `yaml` files and then use it as storage or also allows us to work with `Json String`, `WebRequests`, `Discord webbhooks` and `Serialization/Deserialization of data`

### How can I use SkJson?