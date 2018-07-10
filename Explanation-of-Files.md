# Explanation of Files

## Input

### `compound_dictionary.json`

A json representation of the compound dictionary, loaded in as `compoundDictionary`. This is the dictionary that is used to standardize the chemical names. For consistency, all keys are turned to lowercase and have certain characters removed by the `getKey()` function in `misc_functions.py`. In this way, variants such as “NaAcetate”, “Na-acetate”, and “na acetate” can all be covered by the same “naacetate” key. For information on how the names are standardized, see [INSERT SECTION]

### `unknown_list.json`

A json representation of a list of unknown compounds, loaded in as `unknownList`. This list is used to mark compounds that are pulled out of the `structure.parseDetails()` function, but have no known connection to a chemical compound. As such, this list tells `dictionary_generator.py` to ignore these compounds, as they should not be added to the compound dictionary.  Most of the elements in this list mark errors in the output of `structure.parseDetails()`, which has pulled out strings from the crystallization details which are not compounds. 

### `mixture_compounds.json`

“Mixture compounds” refer to compounds pulled out of the details which actually refer to multiple compounds mixed together. For example, 1M of the "SPG Buffer" from Molecular Dimensions contains 1 M succinic acid, 1 M sodium dihydrogen phosphate, and 1 M glycine. This file gives instructions to the `structure.standardizeNames()` function to separate these types of compounds into their constituent parts. The numbers associated with each component refer to a different quantity depending on whether the concentration of the mixture is reported in a molar or a percent concentration: 
* If reported in a molar concentration, the number refers to the ratio of the component's concentration to the mixture's concentration. For example, if a component is assigned 0.5 and the mixture's concentration is 600 mM, then the component will be assigned a concentration of 300 mM.
* If reported in a percent concentration (as tacsimate is), the number refers to the MOLAR concentration in 100% mixture solution. For example, 100% tacsimate solution is 0.25 M in ammonium citrate. Therefore, a 60% solution of tacsimate would contain 0.15 M ammonium citrate, or 150 mM.

### `pdbs_without_details.json`

As the script `pdb_crystal_database.py` downloads information from the PDB with `fetchStructures()`, it keeps track of PDBs which do not contain crystallization details. To avoid downloading a PDB more than once, this list of PDBs without crystallization details is stored in this file, in json format. Along with the list of PDBs which have already been created into Structure objects, this list is used to narrow down the full list of PDB ids to only those which have not yet been downloaded.

### `replacementSensitive.json` and `replacementLowercase.json`

These two files are ordered dictionaries (using the `collections.OrderedDict` module) used to find and replace specific substrings in the crystallization details to make parsing them easier. Replacement is one of the first steps in the `structure.parseDetails()` function. `replacementSensitive.json` runs first and is case sensitive, while `replacementLowercase.json` and is case insensitive. Replacement will occur in the order that the entries appear in the file. To allow for duplicate entries, the string "$*" is ignored in the dictionary.