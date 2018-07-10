## Table of Contents

[Explanation of Files](#Explanation of Files)

    [Input](#Input)

    [Output](#Output)

# Explanation of Files

## Input

### `compound_dictionary.json`

A json representation of the compound dictionary, loaded in as `compoundDictionary`. This is the dictionary that is used to standardize the chemical names. For consistency, all keys are turned to lowercase and have certain characters removed by the `getKey()` function in `misc_functions.py`. In this way, variants such as “NaAcetate”, “Na-acetate”, and “na acetate” can all be covered by the same “naacetate” key. For information on how the names are standardized, see [INSERT SECTION]

### `unknown_list.json`

A json representation of a list of unknown compounds, loaded in as `unknownList`. This list is used to mark compounds that are pulled out of the `structure.parseDetails()` function, but have no known connection to a chemical compound. As such, this list tells `dictionary_generator.py` to ignore these compounds, as they should not be added to the compound dictionary.  Most of the elements in this list mark errors in the output of `structure.parseDetails()`, which has pulled out strings from the crystallization details which are not compounds. 

### `mixture_compounds.json`

“Mixture compounds” refer to compounds pulled out of the details which actually refer to multiple compounds mixed together. For example, 1M of the "SPG Buffer" from Molecular Dimensions contains 1 M succinic acid, 1 M sodium dihydrogen phosphate, and 1 M glycine. This file, loaded as `mixturesDictionary`, gives instructions to the `structure.standardizeNames()` function to separate these types of compounds into their constituent parts. The numbers associated with each component refer to a different quantity depending on whether the concentration of the mixture is reported in a molar or a percent concentration: 
* If reported in a molar concentration, the number refers to the ratio of the component's concentration to the mixture's concentration. For example, if a component is assigned 0.5 and the mixture's concentration is 600 mM, then the component will be assigned a concentration of 300 mM.
* If reported in a percent concentration (as tacsimate is), the number refers to the MOLAR concentration in 100% mixture solution. For example, 100% tacsimate solution is 0.25 M in ammonium citrate. Therefore, a 60% solution of tacsimate would contain 0.15 M ammonium citrate, or 150 mM.

### `pdbs_without_details.json`

As the script `pdb_crystal_database.py` downloads information from the PDB with `fetchStructures()`, it keeps track of PDBs which do not contain crystallization details. To avoid downloading a PDB more than once, this list of PDBs without crystallization details is stored in this file, in json format. Along with the list of PDBs which have already been created into Structure objects, this list is used to narrow down the full list of PDB ids to only those which have not yet been downloaded.

### `replacementSensitive.json` and `replacementLowercase.json`

These two files are ordered dictionaries (using the `collections.OrderedDict` module) used to find and replace specific substrings in the crystallization details to make parsing them easier. Replacement is one of the first steps in the `structure.parseDetails()` function. `replacementSensitive.json` runs first and is case sensitive, while `replacementLowercase.json` and is case insensitive. Replacement will occur in the order that the entries appear in the file. To allow for duplicate entries, the string "$*" is ignored in the dictionary. For example, it is useful at multiple points to replace double spaces with single spaces. The first entry will appear normally: (`"  ": " "`), but the second will use the ignored string in the key: ("  $*": " ").

### `smiles_dictionary.json`

A dictionary which maps standardized chemical names to SMILES format, loaded as `smilesDictionary `The dictionary must be added to manually, but the function `updateSmilesDictionary()` in `pdb_crystal_database.py` will add new chemical names to the dictionary, mapping to empty strings. Note that mixtures and names which consist of multiple compounds, such as tacsimate and "sodium hydrogen phosphate / potassium dihydrogen phosphate" will map to empty strings, because structures with those compounds should have been expanded into their individual components (see `structure.standardizeNames()`)

### `stop_words.json`

A list of words that should be ignored in the structure.parseDetails() function, loaded as `stopWords`. Most of these words are plain English words, and this list is used to differentiate them from chemical compounds. This list can be added to in `dictionary_generator.py`.

## Output

These files are not included in the repository, but can be created by the scripts to assess and debug the script.

### `compound_frequency.txt`, `unknown_frequency.txt`, and `pending_frequency.txt`

These 3 files show the relative frequencies of different compounds pulled out of the details. `compound_frequency.txt` shows the frequency of recognized compounds (compounds that are in the compound dictionary), `unknown_frequency.txt` shows the frequency of compounds in the unknownList, and `pending_frequency.txt` shows the frequency of compounds in neither (that is, they are pending classification). These files can be created using the function `exportCompoundFrequencies()`, by setting the `mode` parameter to "recognized", "unknown", or "pending" respectively.

### `details.txt`, `sensible_details`, and `unknown_details.txt`

These files are useful in debugging as they show the raw crystallization details for a set of structures, along with the parsed compounds right below. `details.txt` contains every structure, `sensible_details` contains all "sensible" structures (that is, all of their compounds are in the `compoundDictionary`), and `unknown_details.txt` contains all structures which have a compound in the `unknownList`. [HOW TO CREATE THESE FILES]