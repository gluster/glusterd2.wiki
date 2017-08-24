> NOTE: The information on this page may be outdated. This is archived for historical reference.

# Flexible volgen

Volgen is the part of GlusterD that generates the volume graphs for a GlusterFS volume and other related services like the Gluster-NFS server, self-heal daemon etc.

## Problems with Volgen
The volgen code in GlusterD is hard coded in the source. This is in the form of tables and special functions for services. To add a new translator into the GlusterFS graph, a developer is required to modify GlusterD code. This is also not particularly easy, as the current code is also not really easy to understand.

In addition, GlusterD has a hard-coded volume options table, that is used by volgen to correctly set volume options on the right translators and by the 'volume set' command. This requires a developer to modify GlusterD code to even add a simple new option to their translators.

## Requirements for new volgen
The volgen in GD2 needs the following characteristics,

- No code changes must be required in GlusterD to add a new translator into the volume graph
- Provide way to set dependency between translators ie. set up ordering of translators 
- The volume graph structure should be easily modifiable
- (additionally) Adding a new option to a translator shouldn't require changes to GlusterD



## Discussed solutions

These solutions were discussed among a bunch of GlusterFS developers who were gathered in Brno during DevConf.cz 2016. Details were originally captures in this [etherpad](https://public.pad.fsfe.org/p/gluster-gd2-kaushal).

1. Init system style
2. Systemd-units style
3. Template volfile
4. Filters

### SysVinit style

GD2 will provide a directory into which translator can drop their _config files_. The _config files_ are text files which contain information about the translators. The files will be prefixed with numbers, which define the order of the translators in the graph. GD2 will read this directory, sort the file list and use that order as the volume graph order.

#### Positives

- New translators can easily drop in their _config files_
- Translator options can be added in the _config files_
#### Negatives

- Deciding on a proper prefixes will not be an easy task
- Not suitable for building asymmetric graphs.

### SystemD-units style

Similar to the above init style, but instead of using the filename prefixes to specify ordering, the _config files_ will contain systemd style requirements, ie. Before, After. GD2 will read these config files and build a graph

#### Positives

- _Same as init style_

#### Negatives

- Need to write a robust dependency solving graph builder
- Not suitable for building asymmetric graphs

### Template volfile

A template volfile just gives the order of the translators. GD2 will use this template to generate actual volfiles.

#### Positives

- Easy to implement. Lots of text template packages available which will make this easier.

#### Negatives

- New translators will need to modify the template, which is relatively more complex than add a new _config file_
- Will require an alternate method to specify translator options

### Filters

A _filter_ is a script/executable which given a generated volfile and other volume information, will return a modified volfile. GD2 will generate a volfile based on some internal logic, and pass it through the filters, one after another. The final returned volfile will be used.

#### Positives

- Already done for the HekaFS project. Python libraries exist to do this.
- New translators can just drop in their filters

#### Negatives

- (Possibly) Harder to use filters to add new cluster translators (translators with more than 1 child)
- Still doesn't solve the problem of hardcoded graph in GD2.
- Need an alternative method for translator options


## SystemD-units style

From the initial discussion, we had agreed that the SysVinit style approach provided a flexible and easy approach to solve the problem. But I had some later discussions with Csaba, we concluded that ordering based on prefixes is not reliable. The SystemD-units style solution is a better choice, even though we have some complexity implementing it.

### Config file
An example of a possible config file,
```yml
name: dht
default: yes
options:
        - option: dht.subvols-per-directory
          type: int
          max: 
          min:
          description:
          default:
        - option: dht.min-free-disk
          type: percent or size
          max: 
          min:
          description:
          default:
childcount: "distribute"
before: afr stripe ec 
after: performance fuse
```

- _name_ : The name for the translator. This is the base key on which GD2 is going to operate on.
- _default_ : GD2 will search the volume options for `<name>.enabled` to decide if this translator should be enabled or not. If the options is not present, the default value is used.
- _options_ :  A list of translator options. The options should be prefixed with _name_. GD2 will provide simple validation for a fixed set of option types.
- _childcount_: The number of children this translator expects. This will be a key that GD2 can lookup in the volume info to find the number of children, as this differs from volume to volume
- _before_: The translators that should not be parents of this translator
- _after_: The translators that should only be parents to this translator

### Basic flow

- New translators will create their own config files and drop it in the directory specified by GD2
- GD2 will read in all the config files, solve dependencies and form a template graph
- Using the template graph, and the volume info of the volume, GD2 will generate the actual volume graph.
- GD2 will write out this graph to a volfile

#### Volgen other GD2 services
GD2 will only generate the volume graph for bricks and fuse client. Most of the other services like the Gluster-NFS server, self-heal daemon, snapshot daemon etc. are just combinations of the basic brick and client graphs.

Generation of these graphs can be implemented separately from GD2. Some possible approaches to this are,

- The management of these service daemons could be handled as micro-services, to which GD2 will send notifications when it does a graph change, and the service will take care of regenerating it's volfile.
- We could use the filter method to generate volfiles for these services.

#### Volume set
When GD2 forms the _template graph_, it will also create a table of volume options which is a combination of all the options read from the _config files_. This table will be used to assign the correct options to the correct translator.

Ensuring that all options are prefixed by their translator names only, should ensure that no options can be duplicated.

### Prototype

A prototype implementation of this design has been started at [kshlm/glusterd2-volgen][1]. The implementation may have additions to and/or divergence from the design. This wiki will be kept updated with the changes to the design as quickly as possible.

[1]: https://github.com/kshlm/glusterd2-volgen/tree/volgen-systemd-style