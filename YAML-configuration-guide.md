When running Voodoo from the command line via `voodoo`, the configuration is loaded from either a directory or an initial YAML file.

if a directory is specified then it and all of it's subdirectories are scanned looking for YAML files. When found, each YAML file is loaded with the assumption that it contains one or more endpoint configurations. 

If a YAML file is passed then it is assumed that it contains all the endpoints needed to configure the server. Of course it can also contain references to other YAML endpoint files which means you can build a setup where you have the endpoints defined in a number of YAML files, and then have another set of YAML files that are effectively the various scenarios you want. Each scenario referring to the end point files that fit it.

Let's look at an example. Lets suppose we have the following directory and files:

```
files/
    scenarioCheckoutFailure.yml
    happy/
        getConfig.yml
        books.yml
        addToCart.yml 
        checkout.yml 
    sad/
        configOutOfDate.yml
        addToCartFailure.yml 
        checkoutFailure.yml 
```

And assuming `scenarioCheckoutFailure.yml` is

```yaml
- happy/getConfig.yml
- happy/books.yml
- happy/addToCart.yml 
- sad/checkoutFailure.yml 
```

We can create a series of tests
 
| `voodoo` start | test |
|---|---|
| `voodoo -c files/happy` | The happy path tests where finding books, adding them to a cart and checking out works. |
| `voodoo -c files/scenarioCheckoutFailure.yml` | Failure test where everything works until checkout. |
| `voodoo -c files/sad/configOutOfDate.yml` | Failure test where the config fails to load. |


