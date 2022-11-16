When running Voodoo from the command line via `magic`, the configuration is loaded from either a directory or an initial YAML file.

if a directory is specified then it and all of it's subdirectories are scanned looking for YAML files. When found, each YAML file is loaded with the assumption that it contains one or more endpoint configurations. 

If a YAML file is passed then it is assumed that it contains all the endpoints needed to configure the server. Of course it can also contain references to other YAML endpoint files which means you can build a setup where you have the endpoints defined in a number of YAML files, and then have another set of YAML files that are effectively the various scenarios you want. Each scenario referring to the end point files that fit it.