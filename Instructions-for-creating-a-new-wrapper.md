This is in part for my own documentation, and for anyone else who happens to develop more wrappers for the 77 utilities that Quantum ESPRESSO provides.  
To create a wrapper, define a subclass of `qeUtils` that has the `_create_input(self, sim, **kwargs)` and `_update_cuds(self, sim)` methods. The class name should be 'command name minus .x' + 'Utils', e.g. ppUtils, pwUtils, bandsUtils, which refer to the commands pp.x, pw.x, bands.x.
```
class fooUtils(qeUtils)
    def _create_input(self, sim, **kwargs):
 
    def _update_cuds(self, sim, **kwargs):

```
Let's take a more detailed look at _create_input. A majority of commands in Quantum ESPRESSO follow the same input structure, which is a series of cards in an input file. Some of these cards are like this, which I like to call parameters, or params for short:
```
&CARDNAME
  foo = 'bar'
/
```
and some of the cards are like this, which I call system information (sysinfo for short), because it's information about the system to be simulated:
```
CARDNAME {option}
foo 1.0 2.0 3.0
bar 4.0 5.0 6.0
```
The qeUtils class takes care of all of the writing to file in that specific way, so all that needs to be done is to define two dictionaries: `self.params` and `self.sysinfo` (the latter is not always necessary). Since there are often multiple cards in an input, you can make use of a two-level dictionary. For example:
```
self.params = {
  "CARDNAME1": {
    "foo": "bar",
  }
  "CARDNAME2":
    "spam": 0,
    "eggs": 1,
  }
}
```
will produce the following output:
```
&CARDNAME1
  foo = bar
/
&CARDNAME2
  spam = 0
  eggs = 1
/
```
The problem with params is that there are a lot of them in the documentation, and it would be a lot of trouble to set them up in a cuds structure. Remember those `**kwargs`? They will overwrite the default params if put in the following format in the _run command:
```
session._run(simulation = sim, prefix = 'bla', command_type = 'foo', CARDNAME2 = {'spam': 1, eggs: 0})
```

Also, don't forget to call `super()._create_input(sim, **kwargs)` at the end.

Some commands run only in terminal, such as `ev.x`. The way this is currently managed is through `pexpect` and done manually, but a better solution to this is in the works.  

Now, let's focus on _update_cuds. This is a more complicated issue, as you may need to modify `ontology.qe.yml` to satisfy your needs. The general aim of this is to update the structure if information about the simulation has changed or has been added.  

In general, an output file will be created by the command, which can be added the simulation by calling `super()._update_cuds(sim)` at the end of your `_update_cuds` method. Most commands also produce other files, such as `pp.x` which produces `.xsf` files. If the command in question has a custom file like this, your best bet is to add it to the ontology.  

To parse the information from the output file (if it is worth doing so), the approach taken in previous cases is:
```
with open(self._file_path_root + self._session._output_file, 'r') as file:
    lines = file.readlines()
    for i, line in enumerate(lines):
        if condition:
            value = type(line.split(x))
    if sim.get(oclass = oclass_of_cuds_object):
        sim.get(oclass = oclass_of_cuds_object)[0].value = value
        sim.get(oclass = oclass_of_cuds_object)[0].unit = unit
    else:
        sim.add(oclass(value = value, unit = unit))
```
Of course, this is where you'll have to be a bit creative. But the general concept is to find the information in the output file, find where that information belongs in the cuds structure, and update the structure to match the information in the output file.





