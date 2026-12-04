.. _system_requirements:

###################
System Requirements
###################

.. _software_requirements:

=====================
Software Requirements
=====================

To build and run GCHP your compute :term:`environment` needs the
following software:

* Git
* Make (or GNUMake)
* CMake version ≥ 3.24
* UDUNITS2
* Compilers (C, C++, and Fortran):

  - Intel compilers versions 2019-2021, or
  - GNU compilers versions ≥ 10 and < 14.3

* MPI (Message Passing Interface)

  - OpenMPI 4.x (not 5.x), or
  - IntelMPI, or
  - MVAPICH2, or
  - MPICH, or
  - other MPI libraries might work too

* HDF5
* NetCDF (with C, C++, and Fortran support)
* Earth System Modeling Framework (ESMF) version 8.6.1+. Prior
  versions are not compatible with the version of MAPL used in GCHP.

Your system administrator should be able to tell you if this software
is already available on your cluster, and if so, how to activate
it. If it is not already available, they might be able to build it for
you. If you need to build GCHP's dependencies yourself other than ESMF
then see our supplemental guide entitled :ref:`spackguide`.

Environment File
----------------

Set up an environment file that loads the needed libraries and also
defines these environment variables needed for GCHP. Here is an
example of what the library load and variable exports might look like
in your environment file. This example uses GNU compilers and OpenMPI,
but there are notes in the comments on how to use Intel instead. The commands
to load modules on your system may be different than in this example. Contact
your system administrator if you need help finding libraries on your system.

.. code-block:: bash

   # NOTE: Modules listed here are for the Harvard Cannon cluster,
   # but modules on your system will probably be named differently
   module purge
   module load gcc/12.2.0-fasrc01             # gcc / g++ / gfortran
   module load openmpi/4.1.4-fasrc01          # MPI
   module load netcdf-c/4.9.2-fasrc01         # netcdf-c
   module load netcdf-fortran/4.6.0-fasrc02   # netcdf-fortran
   module load flex/2.6.4-fasrc01             # Flex lexer (needed for KPP)
   module load cmake/3.25.2-fasrc01           # CMake (needed to compile)

   umask 022                                  # Make all files world-readable by default

   # NetCDF
   if [[ "x${NETCDF_HOME}" == "x" ]]; then
       export NETCDF_HOME=${NETCDF_C_HOME}
   fi
   export NETCDF_ROOT=${NETCDF_HOME}
   export NETCDF_FORTRAN_ROOT=${NETCDF_FORTRAN_HOME}

   # Compilers
   export CC=gcc                         # C compiler (use icx for Intel)
   export CXX=g++                        # C++ compiler (use icx for Intel)
   export FC=gfortran                    # Fortran compiler (use ifort for Intel)

   # MPI
   export MPI_ROOT=${MPI_HOME}           # Path to MPI library

   # ESMF (includes everything needed to build ESMF as well as use it in GCHP)
   export ESMF_COMPILER=gfortran         # Fortran compiler (use intel for Intel)
   export ESMF_COMM=openmpi              # MPI (use intelmpi for IntelMPI)
   export ESMF_DIR=/home/ESMF/ESMF       # Path to ESMF repository within a generic directory called ESMF
   export ESMF_INSTALL_PREFIX=${ESMF_DIR}/INSTALL_gnu12.2_openmpi4.1
   export ESMF_ROOT=${ESMF_INSTALL_PREFIX}
   #----------------------------------------------------------------------------
   # ESMF does not build with GCC12 without the following work-around
   # for a type mismatch error (https://trac.macports.org/ticket/60954)
   export ESMF_F90COMPILEOPTS="-fallow-argument-mismatch -fallow-invalid-boz"
   #----------------------------------------------------------------------------

Note that this example is set up with environment variables needed to
build ESMF so that you may use it for both the initial ESMF build as
well as subsequent GCHP runs. Not all of these ESMF environment
variables are needed to actually run GCHP, but including them is
useful to keep track of the ESMF install you are using. More
information on installing ESMF is in the next section.

Installing ESMF
---------------

If you have all of the needed libraries except ESMF then you will need to
download and build ESMF yourself. The ESMF git repository is available
to clone from `github.com/esmf-org/esmf <https://github.com/esmf-org/esmf>`__. Use
:code:`git tag` to browse versions available and then :code:`git
checkout tags/tag_name` to checkout the version.

.. code-block:: console

   $ git clone https://github.com/esmf-org/esmf ESMF
   $ cd ESMF
   $ git tag
   $ git checkout tags/v8.6.1

If you have previously downloaded ESMF you can use your same clone to
checkout and build a new ESMF version. Use the same steps as above
minus the first step of cloning.

Once you have downloaded ESMF and checked out the version you would
like to build, browse the file :file:`ESMF/README.md` to familiarize
yourself with ESMF documentation. You do not need to visit the
documentation for doing a basic build of ESMF following this
tutorial. However, if you are interested in learning more about ESMF
and its options then you can use this guide.

ESMF requires that you define environment variables
:envvar:`ESMF_COMPILER`, :envvar:`ESMF_COMM`, and :envvar:`ESMF_DIR`, and
also export environment variables :envvar:`CC`, :envvar:`CXX`,
:envvar:`FC`, and :envvar:`MPI_ROOT`.
Set up an environment file that loads the needed libraries and also
defines these environment variables. If you already have a GEOS-Chem
environment file set up then you can copy it or repurpose it by
including the environment variables needed for ESMF. See the previous
section for an example.

You can create multiple ESMF builds. This is useful if you want to use
different libraries for the same version of ESMF, e.g. to run GCHP with
either Intel or GNU compilers, or if you want to use newer ESMF versions
without deleting your old one. To set yourself up to allow multiple
builds you should export environment variable
:envvar:`ESMF_INSTALL_PREFIX` and define it as a subdirectory within
:envvar:`ESMF_DIR`. Include details about that particular build
to distinguish it from others. For example:

.. code-block:: bash

   export ESMF_INSTALL_PREFIX=${ESMF_DIR}/INSTALL_ESMF8.6.1_gfortran12.2_openmpi4.1

Using this install in GCHP will require setting :envvar:`ESMF_ROOT` to
the install directory. Add the following line to your ESMF environment
file if you plan on repurposing it for use with GCHP. Otherwise
remember to add it to your GCHP environment file along with the
assignment of :envvar:`ESMF_INSTALL_PREFIX`.

.. code-block:: bash

   export ESMF_ROOT=${ESMF_INSTALL_PREFIX}

Once you are ready to build execute the following commands:

.. code-block:: console

   $ source path/to/your/env/file
   $ cd $ESMF_DIR
   $ make -j &> compile.log

Once compilation completes check the end of :file:`compile.log` to see
if compilation was successful. You may run into known errors with
compiling certain ESMF versions with GNU and Intel compilers. If you
run into a problem with GNU you can try adding this to your
environment file, resourcing it, and then rebuilding.

.. code-block:: console

   # ESMF may not build with GCC without the following work-around
   # for a type mismatch error (https://trac.macports.org/ticket/60954)
   if [[ "x${ESMF_COMPILER}" == "xgfortran" ]]; then
      export ESMF_F90COMPILEOPTS="-fallow-argument-mismatch -fallow-invalid-boz"
   fi

If you run into a problem with Intel compilers then try the following.

.. code-block:: console

   # Make sure /usr/bin comes first in the search path, so that the build
   # will find /usr/bin/gcc compiler, which ESMF uses for preprocessing.
   # Also unset the ESMF_F90COMPILEOPTS variable, which is only needed for GNU.
   if [[ "x${ESMF_COMPILER}" == "xintel" ]]; then
      export PATH="/usr/bin:${PATH}"
      unset ESMF_F90COMPILEOPTS
   fi

Once you have a successful run then install ESMF using this command:

.. code-block:: console

   $ make install &> install.log

Check the end of file :file:`install.log`. A message that installation
was complete should be there if ESMF installation was a success.

If all went well there should now be a folder in the top-level ESMF
directory corresponding to what you defined as environment variable
:envvar:`ESMF_INSTALL_PREFIX`. Archive your compile and install logs
to that directory.

.. code-block:: console

   $ mv compile.log $ESMF_INSTALL_PREFIX
   $ mv install.log $ESMF_INSTALL_PREFIX

Calling make builds ESMF and calling make install places the build
into your install directory. In that folder the build files are placed
within subdirectories such as bin and lib, among others. The install
directory is not deleted when you clean ESMF source code with
:code:`make distclean` in the top-level ESMF directory. Therefore you
can clean and rebuild ESMF with different combinations of
libraries and versions in advance of needing them to build and
run GCHP. Just remember to clean the source code and source the
environment file you intend to use prior to creating a new build.
Make sure you specify a different :code:`${ESMF_INSTALL_PREFIX}` for
each unique build so as not to overwrite others.

Below is a complete summary of build steps, including cleanup at the
end and moving logs files and your environment file to the install
directory for archiving. This is a complete list of command line steps
assuming you have a functional environment file with correct install
path and have checked out the version of ESMF you wish to build.

.. code-block:: console

   $ cd $ESMF_DIR
   $ make distclean
   $ source path/to/env/file/with/unique/ESMF_INSTALL_PREFIX
   $ make &> compile.log
   $ make install &> install.log
   $ mv compile.log $ESMF_INSTALL_PREFIX
   $ mv install.log $ESMF_INSTALL_PREFIX
   $ cp /path/to/your/env/file $ESMF_INSTALL_PREFIX

.. _hardware_requirements:

=====================
Hardware Requirements
=====================

High-end HPC infrastructure is not required to use GCHP effectively.
Gigabit Ethernet and two nodes is enough for returns on performance
compared to GEOS-Chem Classic.

Bare Minimum Requirements
-------------------------

- 6 cores
- 32 GB of memory
- 100 GB of storage for input and output data

Running GCHP on one node with as few as six cores is possible but we
recommend this only for testing short low resolution runs such as
running GCHP for the first time and for debugging. These bare minimum
requirements are sufficient for running GCHP at C24.

.. note::

   When you create a GCHP run directory, the resolution will be set to
   C90 by default, which is our recommended resolution for most
   scientific applications.  To run GCHP with the bare-minimum
   requirements, change :envvar:`CS_RES` from 90 to 24 in
   :file:`setCommonRunSettings.sh` and reduce the amount of cores and
   memory requested in your run script.  For more information, please
   see :ref:`rundir-config-compute` and :ref:`rundir-config-grid-res`.

Recommended Minimum Requirements
--------------------------------

- 2 nodes, preferably ≥24 cores per node
- Gigabit Ethernet (GbE) interconnect or better
- 100+ GB memory per node
- 1 TB of storage, depending on your input and output needs

These recommended minimums are adequate to effectively use GCHP in
scientific applications. These runs should be at grid resolutions at
or above C90 which is approximately 1x1 degree.


Big Compute Recommendations
---------------------------

- 5--50 nodes, or more if running at C720 (12 km grid)
- >24 cores per node (the more the better), preferably Intel Xeon
- High throughput and low-latency interconnect, preferably InfiniBand
  if using ≥500 cores
- 1 TB of storage, depending on your input and output needs

These requirements can be met by using a high-performance-computing
cluster or a cloud-HPC service like AWS.


General Hardware and Software Recommendations
---------------------------------------------

- Hyper-threading may improve simulation throughput, particularly at
  low core counts

- MPI processes should be bound sequentially across cores and
  nodes. For example, a simulation using two nodes with 24 processes
  per node should bind ranks 0-23  on the first node and ranks 24-47
  on the second node. This should be the default, but it's worth
  checking if your performance is lower than expected. With OpenMPI
  the :literal:`--report-bindings` argument will show you how
  processes are ranked and bound.

- If using IntelMPI include the following your environment setup to
  avoid a run-time error:

.. code-block:: bash

    export I_MPI_ADJUST_GATHERV=3
    export I_MPI_ADJUST_ALLREDUCE=12

- If using OpenMPI and a large number of cores (>1000) we recommend
  enabling the MAPL o-server functionality for writing restart files,
  thereby speeding up the model. This is set automatically when
  executing :file:`setCommonRunSettings.sh` if using over 1000
  cores. You can also toggle whether to use it manually in that file.
