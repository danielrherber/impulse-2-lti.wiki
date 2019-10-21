See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed 

Changes
- Changed many default options in src/impulse2LTI_opts.m
- Changed plot functions in src/plot/

Features
- Added MFX 23629 as a dependency in INSTALL_impulse2LTI.m
- Added cases for many different methods (most not yet implemented) in src/impulse2LTI.m
- Added new block matrices method for combining basis functions in src/impulse2LTI_matrices.m
- Added a number of additional examples in examples/
- Added multiple variations on the Prony basis function method (src/fitting/impulse2LTI_fitting_basis_pbf.m and src/fitting/impulse2LTI_fitting_basis_pbf_ls.m)
- Added Prony's method (src/fitting/impulse2LTI_fitting_prony.m)
- Added imp2ss method (src/fitting/impulse2LTI_fitting_imp2ss.m)