= Downloading the Structures from the PDB =

If you wish to update the database with information from newer structures, or can't access the pre-built structure file, then you can use the <code>download_structures.py</code> script to download structure information from the PDB and put it into a serialized structure file.

== Creating the Structure File from Scratch ==

If you want to update the database to include new information from the PDB, or downloading the file is not an option, the structure file can be created from scratch by scraping data from the PDB. Note that depending on internet speed this process takes 5-10 hours, so unless it is important to collect new information not included in the original file, it is recommended to download the original file.

=== The <code>fetchStructures()</code> function ===

The function <code>fetchStructures()</code> is responsible for building the structure file. In order to avoid downloading the information of a PDB ID that is already in the database, as well as to allow segmented downloading, the function can take a partially built structure file as an input as well as an output, ignoring PDB IDs which are already in the structure file. The function also ignores PDB IDs that don't have crystallization details associated with them (see [https://github.com/maxdudek/crystallizationDatabase/wiki/Explanation-of-Files#codepdbs_without_detailsjsoncode <code>pdbs_without_details.json</code>]. If either of these files are not found, the function will create them and load them with the relevant information as it progresses. In order to account for changes to the PDB, the function includes parameters to configure which PDB IDs are ignored (see the in-code documentation for details) - if a PDB ID that already has a structure in the structure file is downloaded again, it will be updated. However, by far the easiest and simplest way to update the structure file is to remove it and the <code>pdbs_without_details.json</code> file and start from scratch.

=== Creating the Structure File From Scratch ===

If the structures file can't be downloaded, or needs to be updated, it can be created by scraping information from the PDB. If the structure file is being updated, it should be removed from the directory before beginning. To also re-check PDB IDs in <code>pdbs_without_details.json</code> for newly added details, simply remove the file and it will be recreated.

If the <code>pdb_crystal_database.py</code> script has been imported, call:

<source lang="python">
fetchStructures(getAllPdbs())
</source>

<code>getAllPdbs()</code> will fetch a current list of every PDB ID in the database.

Once the script is running, it will check every PDB ID for crystallization details, adding to <code>pdbs_without_details.json</code> if there are none, and to <code>structures.pkl</code> if there are. It is completely safe to exit the script by KeyboardInterrupt (Ctrl+C). By default, the function saves to the structure file every 100 PDBs, meaning if the script exits, ~50 unsaved structures will be lost. However, when the script is run again, these structures will simply be re-downloaded. This number can be tweaked by the optional saveFrequency parameter. Increasing this number will save less frequently and will thus be faster, but more structures will have to be re-downloaded if the script is quit. Occasionally some PDB information requests will timeout, but they can easily be downloaded by running the script again. To confirm that all of the PDBs are complete, the function will print a message that all of the PDBs have been ignored. This means that every PDB in the inputed list either doesn't have details (and is in <code>pdbs_without_details.json</code>), or has details and has already been added to the structure file.