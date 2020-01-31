 ## Run GEOS-AERO DA

1 - git clone fv3-bundle: https://github.com/JCSDA/fv3-bundle.git

2 - git clone geos-aero: https://github.com/JCSDA/geos-aero.git or uncomment geosaero project in CMakelist.txt

3 - source /home/vbuchard/bin/jedi_modeles_intel17

3 - In fv3-bundle:
./buildscripts/build_discover.sh -b release -c (if different than intel-17.0.7.259)

4 - in the build dir:
 fv3-jedi/test
 ctest -N to have the list of the tests, the 2 we are interested are:
        - test_fv3jedi_bumpparameters_loc_geos_aero
        - test_fv3jedi_3denvar_geos_aero
  the .yaml associated with them in testinput/:  
        - bumpparameters_loc_geos_aero.yaml
        - 3denvar_geos_aero.yaml
 to run them: ctest -V -R test_fv3jedi_bumpparameters_loc_geos_aero (needs to be run first)

Files that needs to be changed with resolution (if C90):
       - input_geos_c90.nml with layout = 6,6 for 216 cores
       - filename_bkgd
       - members filename_bkgd (native grid)

Before to run it, some resource files need to be present in fv3-jedi/test:
       - Chem_MieRegistry.rc
       - geosaod.rc
and in Data the optics tables. It is been taken care in the CMakelist.txt if the geos-aero repo is found. If it does not find it, it will skip building the test for geos-aero and linking all needed files.

The test run works for 2018 04 15 00z at C12 resolution with only 5 members.

C90 tests yaml and members for 2018/08/02 12z can be found under /home/vbuchard/workspace/JEDI/EXPERIMENT/:
- bumpparameters_loc_geos_aero.yaml
- 3denvar_geos_aero_C90.yaml   

the C90 bkg file and the members are under /home/vbuchard/workspace/JEDI/AMS/20180802_12z/JEDI_TEST/Data/inputs/geos_c90/




 



