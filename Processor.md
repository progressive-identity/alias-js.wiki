# Processor

In Alias, a processor is a Javascript module which describes the model of the
data of a given provider. There is one per provider, and is hot loaded by an
authorization server when transferring data to a client.

This page describes how to build a processor.

## Create a new processor

Let's say we want to create the processor for data coming from Google. The first
thing you want to do is to get a data dump from this service to test your model.

Then, if not already done, [clone the Alias's repository][repo] and go to the
`processor/providers/` folder. The provider being Google, we naturally set the
scope's provider to `google`. Therefore create a file named `google.js`.

Edit the file and adds the following lines:

```javascript
// Instantiate a new processor
const proc = new Processor({
    // ... for the service Google
    name: "Google",

    // ... with this URL
    url: "https://myaccount.google.com/",
});

module.exports = proc;
```

## Register a new resource path

Now we have instantiated a new processor, we are able to register new resources
path. A resource path is the second part of the scope, specifying a subset of
the data given by a provider.

For this example, we will start with the Google Search data. There are
stored in the file `Takeout/My Activity/Search/MyActivity.json`, whose content
looks like the following:

```json
[
  {
    "header": "Search",
    "title": "Searched for foobar",
    "time": "2019-07-09T19:36:48.230Z",
    "products": ["Search"]
  },
  ...
]
```

It is an array of JSON objects, describing searches performed by the user. To
manage this kind of data, we first need to set a resource path for Google
Search. Let's take `my_activity.search`.

Now we need to create a new handler which will be called when a client is
requesting to access Google Search data. This handler is responsible to fetch
the data from the given original files, filter them given the client's
predicates and fields, and return the filtered values. The following code do
that for Google Search:

```javascript
proc.path("my_activity.search")
    // Set an human description for this resource path
    .desc("Google Search Data")

    // Declare an handler for this resource path
    .handler(ctx => {
        // Open the MyActivity.json
        ctx.open("Takeout/My Activity/Search/MyActivity.json", (path, reader) => {
            // If reader is null, file was not found
            if (!reader) {
                return;
            }

            // ... else, reader is a stream reader of the data of the file. For
            // this file, the data is a JSON object and can be deserialized with
            // the helper method ".json()" which will return the JSON value
            // stored in the file.
            const searches = reader.json();

            // We need to filter this data. The helper method "ctx.filter(array)"
            // takes as input the an array of data to filter, and returns the
            // data matching the scope given by the client.
            const filteredSearches = ctx.filter(searches);

            // Now the data is filtered, we need to write it in the archive
            // which will be sent to the client. To do so, use the method
            // "ctx.write(path, value)". Because "value" is an object, it will
            // be automatically serialized into JSON.
            ctx.write(path, filteredSearches);

            // And that's it!
        })
    })
```

### Data model

The data model of a given resource path can be described with the method
`.model()`. The description follows the [Swagger API specification][swagger].

```javascript
proc.path("my_activity.search")
    .desc("Google Search Data")
    .handler(ctx => {
        ctx.open("Takeout/My Activity/Search/MyActivity.json", (path, reader) => {
            if (!reader) { return; }
            ctx.write(path, ctx.filter(reader.json()));
        })
    })
    .model("Takeout/My Activity/Search/MyActivity.json", {

    })

```

### Writing additional files

It is possible a index of data references additional files present in the
archive. For example, the Google Assistant data stores every interactions of the
user with their Google Assistant, and the audio recordings of the user's voice
in a .MP3 file.

For the Google Assistant data, whose resource path would be
`my_activity.assistant`, the handler would look like this:

```javascript
proc.path("my_activity.assistant")
    .desc("Google Assistant data")
    .handler(ctx => {
        ctx.open("Takeout/My Activity/Assistant/MyActivity.json", (path, reader) => {
            if (!reader) {
                return;
            }

            const index = ctx.filter(reader.json());
            ctx.write(path, index);

            // Iterate over every filtered interactions
            for (const i of index) {
                // Iterate over every audo recordings linked with the interaction i
                for (const af of i.audoFiles || []) {
                    // Copy the audio recordings to the client
                    ctx.copy("Takeout/My Activity/Assitant/" + af);
                }
            }
        }
    })
```

[repo]: https://github.com/progressive-identity/proposal-2
[swagger]: https://swagger.io/