## Running GEOS-AERO DA

1 - git clone fv3-bundle: [[https://github.com/JCSDA/fv3-bundle.git]]

2 - git clone geos-aero: https://github.com/JCSDA/geos-aero.git and do a ``make`` in the build directory after doing 3 and 4 below.

or try uncomment geosaero project in CMakelist.txt and do 3 and 4 below.

3 - source /home/vbuchard/bin/jedi_modeles_intel17

4 - In fv3-bundle:
./buildscripts/build_discover.sh -b release -c (if different than intel-17.0.7.259)

5 - in the build directory:

 ``cd fv3-jedi/test`` 

 ``ctest -N`` to have a list of the available tests, the 2 we are interested are:

        test_fv3jedi_bumpparameters_loc_geos_aero
        test_fv3jedi_3denvar_geos_aero

  the ``.yaml`` associated with them are in ``testinput/``:  

        bumpparameters_loc_geos_aero.yaml
        3denvar_geos_aero.yaml

 to run them: 

        ctest -V -R test_fv3jedi_bumpparameters_loc_geos_aero (needs to be run first)

Files that needs to be changed with resolution (if C90):

        input_geos_c90.nml with layout = 6,6 for 216 cores (located in fv3-jedi/test/Data/fv3files/)
        filename_bkgd
        members: filename_bkgd (on native grid)

In order to have the AOD simulator to work, some resource files need to be present in ``fv3-jedi/test``:

        Chem_MieRegistry.rc
        geosaod.rc

and in ``Data/``:  the optic tables for each type of aerosols. It is been taken care in the CMakelist.txt if the geos-aero repository (or geosaero project) is found. If it does not find it, it will skip building the tests for geos-aero and linking all needed files.

The tests work for 2018-04-15-00z at C12 resolution with only 5 members.

``C90 tests .yaml, bkg and members files`` for 2018-08-02 12z can be found under ``/home/vbuchard/workspace/JEDI/EXPERIMENT/``:

        bumpparameters_loc_geos_aero.yaml
        3denvar_geos_aero_C90.yaml   

the C90 bkg and members files are under ``inputs/geos_c90/``

6 - First test: BUMP localization at C90: get the command line from running the C12 test and run it with the number of CPU needed and your .yaml located in your personal directory (after updating the layout numbers in input_geos_c90.nml located in Data/fv3files), for example:

`` /usr/local/intel/2017/compilers_and_libraries_2017.7.259/linux/mpi/bin64/mpirun -np 216 /home/vbuchard/workspace/JEDI/fv3-bundle/build-intel-17.0.7.259-release-default/bin/fv3jedi_parameters.x 
 /home/vbuchard/workspace/JEDI/EXPERIMENT/bumpparameters_loc_geos_aero.yaml testoutput/bumpparameters_loc_geos_aero.run``

* Note: check that your ``test/data/bump/`` directory is empty after changing the resolution.

7 - Second test: 3DenVar at C90, for example:

``/usr/local/intel/2017/compilers_and_libraries_2017.7.259/linux/mpi/bin64/mpirun -np 216 /home/vbuchard/workspace/JEDI/fv3-bundle/build-intel-17.0.7.259-release-default/bin/fv3jedi_var.x /home/vbuchard/workspace/JEDI/EXPERIMENT/3denvar_geos_aero_C90.yaml testoutput/3denvar_geos_aero.run``

* Note: for the same resolution, if you are just making changes in the 3denvar_geos_aero.yaml file, no need to run BUMP again.
 



