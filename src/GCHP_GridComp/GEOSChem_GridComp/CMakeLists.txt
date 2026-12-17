# GEOSChem_GridComp/CMakeLists.txt

# Local variables
set(GC_EXTERNAL_CONFIG      TRUE)
set(CLOUDJ_EXTERNAL_CONFIG  TRUE) # Not Cloud-J standalone
set(HETP_EXTERNAL_CONFIG    TRUE) # Not HETP standalone test
set(HEMCO_EXTERNAL_CONFIG   TRUE) # Not HEMCO standalone
set(GTMM                    FALSE)
set(MECH "fullchem" CACHE STRING "Name of the chemistry mechanism to use")
set(EXTERNAL_GRID           TRUE)
set(GCHP_WRAPPER            TRUE)
set(MODEL_GCHP              TRUE)
set(MAPL_ESMF               TRUE)
set(USE_ESMF                TRUE)

# MAPL3 (in development): GEOS-Chem libraries are linked into shared
# libraries loaded at run time, so they must be position-independent
if(MAPL3)
  set(CMAKE_POSITION_INDEPENDENT_CODE ON)
endif()

# Cached variables
set(USE_REAL8 ON CACHE BOOL
  "Switch to set flexible precision 8-byte floating point real"
)
set(RRTMG OFF CACHE BOOL
  "Switch to build RRTMG as a component of GEOS-Chem"
)
set(TOMAS OFF CACHE BOOL
  "Switch to build TOMAS as a component of GEOS-Chem"
)
#-----------------------------------------------------------------------------
# NOTE: TOMAS is not yet compatible with the Luo and Yu (2023) wetdep
# scheme, so turn LUO_WETDEP off when TOMAS=ON, at least for the time being.
set(LUO_WETDEP ON CACHE BOOL
  "Switch to build the Luo and Yu (2023) wetdep scheme into GEOS-Chem"
)
if(TOMAS AND LUO_WETDEP)
  message(STATUS
    "TOMAS is not yet compatible with the Luo and Yu (2023) wetdep "
    "scheme; building with LUO_WETDEP=OFF."
  )
  set(LUO_WETDEP OFF)
endif()
#-----------------------------------------------------------------------------
set(FASTJX OFF CACHE BOOL
  "Switch to use legacy FAST-JX photolysis in GEOS-Chem"
)
set(KPPSA OFF CACHE BOOL
  "Switch to build the KPP-Standalone Box Model"
)

# Only allow turning on Jacobian run if using carbon simulation
set(JACOBIAN OFF CACHE BOOL
  "Switch to build the Jacobian carbon run"
)
if(${JACOBIAN})
  if(NOT ${MECH} MATCHES "carbon")
    message(FATAL_ERROR "JACOBIAN can only be used with the carbon mechanism!")
  endif()
endif()

# Load balancing on by default, but turn off if using KPP standalone
set(MPI_LOAD_BALANCE ON CACHE BOOL
  "Switch to apply MPI load balance in chemistry if using GCHP"
)
if(${KPPSA})
  set(MPI_LOAD_BALANCE OFF)
endif()

# Add directories to build
add_subdirectory(Cloud-J EXCLUDE_FROM_ALL)
add_subdirectory(HETP EXCLUDE_FROM_ALL)
add_subdirectory(HEMCO EXCLUDE_FROM_ALL)
add_subdirectory(geos-chem EXCLUDE_FROM_ALL)

# Configure build properties for GEOS-Chem
target_compile_definitions(GEOSChemBuildProperties INTERFACE
  USE_ESMF EXTERNAL_GRID NC_HAS_COMPRESSION MODEL_GCHP
  $<$<BOOL:${USE_REAL8}>:USE_REAL8>
  $<$<BOOL:${RRTMG}>:RRTMG>
  $<$<BOOL:${ADJOINT}>:ADJOINT>
  $<$<BOOL:${REVERSE_OPERATORS}>:REVERSE_OPERATORS> 
  $<$<BOOL:${TOMAS}>:TOMAS>
  $<$<STREQUAL:${TOMAS_BINS},15>:TOMAS15>
  $<$<STREQUAL:${TOMAS_BINS},40>:TOMAS40>
  $<$<BOOL:${LUO_WETDEP}>:LUO_WETDEP>
  $<$<BOOL:${FASTJX}>:FASTJX>
  $<$<BOOL:${KPPSA}>:KPPSA>
  $<$<BOOL:${JACOBIAN}>:JACOBIAN>
  $<$<BOOL:${MPI_LOAD_BALANCE}>:MPI_LOAD_BALANCE>
)

if(MAPL3)
  # MAPL3 (in development): link the single MAPL target and define MAPL3
  target_compile_definitions(GEOSChemBuildProperties INTERFACE MAPL3)
  target_link_libraries(GEOSChemBuildProperties INTERFACE
      $<LINK_ONLY:MAPL>
      $<LINK_ONLY:FVdycoreCubed_GridComp>
      $<LINK_ONLY:HCOI_MAPL_ESMF>
      $<$<BOOL:${OMP}>:OpenMP::OpenMP_Fortran>
      MPI::MPI_C MPI::MPI_Fortran
  )
  target_include_directories(GEOSChemBuildProperties INTERFACE
      $<TARGET_PROPERTY:MAPL,INTERFACE_INCLUDE_DIRECTORIES>
      $<TARGET_PROPERTY:FVdycoreCubed_GridComp,INTERFACE_INCLUDE_DIRECTORIES>
      $<TARGET_PROPERTY:HCOI_MAPL_ESMF,INTERFACE_INCLUDE_DIRECTORIES>
      ${CMAKE_Fortran_MODULE_DIRECTORY}
  )
else()
  # MAPL2
  target_link_libraries(GEOSChemBuildProperties INTERFACE
      $<LINK_ONLY:MAPL.base>
      $<LINK_ONLY:FVdycoreCubed_GridComp>
      $<LINK_ONLY:HCOI_MAPL_ESMF>
      $<$<BOOL:${OMP}>:OpenMP::OpenMP_Fortran>
      MPI::MPI_C MPI::MPI_Fortran
  )
  target_include_directories(GEOSChemBuildProperties INTERFACE
      $<TARGET_PROPERTY:MAPL.base,INTERFACE_INCLUDE_DIRECTORIES>
      $<TARGET_PROPERTY:FVdycoreCubed_GridComp,INTERFACE_INCLUDE_DIRECTORIES>
      $<TARGET_PROPERTY:HCOI_MAPL_ESMF,INTERFACE_INCLUDE_DIRECTORIES>
      ${CMAKE_Fortran_MODULE_DIRECTORY}
  )
endif()

set(GEOSChem_Fortran_FLAGS_Intel
    -cpp -w -auto -noalign "SHELL:-convert big_endian" "SHELL:-fp-model source"
    -mcmodel=medium -shared-intel -traceback -DLINUX_IFORT
    CACHE STRING "GEOSChem compiler flags for all build types with Intel compilers"
)
set(GEOSChem_Fortran_FLAGS_RELEASE_Intel
   -O2
    CACHE STRING "GEOSChem compiler flags for build type release with Intel compilers"
)
set(GEOSChem_Fortran_FLAGS_RELWITHDEBINFO_Intel
    -O2
    CACHE STRING "GEOSChem compiler flags for build type relwithdebinfo with Intel compilers"
)
set(GEOSChem_Fortran_FLAGS_DEBUG_Intel
    -g -O0 "SHELL:-check arg_temp_created" "SHELL:-debug all" -fpe0 -ftrapuv -check,bounds
    CACHE STRING "GEOSChem compiler flags for build type debug with Intel compilers"
)

set(GEOSChem_Fortran_FLAGS_GNU
    -cpp -w -std=legacy -fautomatic -fno-align-commons
    -fconvert=big-endian -fno-range-check -mcmodel=medium
    -fbacktrace -g -DLINUX_GFORTRAN -ffree-line-length-none
    CACHE STRING "GEOSChem compiler flags for all build types with GNU compilers"
)
set(GEOSChem_Fortran_FLAGS_RELEASE_GNU
   -O3 -funroll-loops
   CACHE STRING "GEOSChem compiler flags for build type release with GNU compilers"
)
set(GEOSChem_Fortran_FLAGS_RELWITHDEBINFO_GNU
   -O3 -funroll-loops
   CACHE STRING "GEOSChem compiler flags for build type relwithdebinfo with GNU compilers"
)
set(GEOSChem_Fortran_FLAGS_DEBUG_GNU
    -g -gdwarf-2 -gstrict-dwarf -O0 -Wall -Wextra -Wconversion -Warray-temporaries
    -fcheck=array-temps -ffpe-trap=invalid,zero,overflow -finit-real=snan
    -fcheck=bounds -fcheck=pointer
    CACHE STRING "GEOSChem compiler flags for build type debug with GNU compilers"
)
set(CMAKE_Fortran_FLAGS "")
set(CMAKE_Fortran_FLAGS_RELEASE "")
set(CMAKE_Fortran_FLAGS_Debug "")
set(CMAKE_Fortran_FLAGS_RelWithDebInfo "")

set(GEOSChem_SUPPORTED_COMPILER_IDS "Intel" "GNU")
if(NOT CMAKE_Fortran_COMPILER_ID IN_LIST GEOSChem_SUPPORTED_COMPILER_IDS)
   message(FATAL_ERROR "GEOSChem does not support ${CMAKE_Fortran_COMPILER_ID} compilers")
endif()

#---------------------------------------------------------------------
# Assign comiler options to build properties
#---------------------------------------------------------------------
target_compile_options(GEOSChemBuildProperties
   INTERFACE
   $<$<STREQUAL:${CMAKE_Fortran_COMPILER_ID},Intel>:
      ${GEOSChem_Fortran_FLAGS_Intel}
      $<$<CONFIG:Debug>:${GEOSChem_Fortran_FLAGS_DEBUG_Intel}>
      $<$<CONFIG:RelWithDebInfo>:${GEOSChem_Fortran_FLAGS_RELWITHDEBINFO_Intel}>
      $<$<CONFIG:Release>:${GEOSChem_Fortran_FLAGS_RELEASE_Intel}>
   >
   $<$<STREQUAL:${CMAKE_Fortran_COMPILER_ID},GNU>:
      ${GEOSChem_Fortran_FLAGS_GNU}
      $<$<CONFIG:Debug>:${GEOSChem_Fortran_FLAGS_DEBUG_GNU}>
      $<$<CONFIG:RelWithDebInfo>:${GEOSChem_Fortran_FLAGS_RELWITHDEBINFO_GNU}>
      $<$<CONFIG:Release>:${GEOSChem_Fortran_FLAGS_RELEASE_GNU}>
   >
)

target_compile_definitions(GEOSChemBuildProperties
    INTERFACE
    $<$<STREQUAL:${CMAKE_Fortran_COMPILER_ID},Intel>:LINUX_IFORT>
    $<$<STREQUAL:${CMAKE_Fortran_COMPILER_ID},GNU>:LINUX_GFORTRAN>
)

# Print the options that are turned on in GEOS-Chem
list(INSERT CMAKE_MODULE_PATH 0 ${CMAKE_CURRENT_SOURCE_DIR}/geos-chem/CMakeScripts)
include(GC-Helpers)
gc_pretty_print(SECTION "Settings")
gc_pretty_print(VARIABLE MECH OPTIONS "fullchem" "carbon" "custom")
gc_pretty_print(VARIABLE OMP IS_BOOLEAN)
gc_pretty_print(VARIABLE USE_REAL8 IS_BOOLEAN)
gc_pretty_print(VARIABLE APM IS_BOOLEAN)
gc_pretty_print(VARIABLE TOMAS IS_BOOLEAN)
gc_pretty_print(VARIABLE RRTMG IS_BOOLEAN)
gc_pretty_print(VARIABLE GTMM IS_BOOLEAN)
gc_pretty_print(VARIABLE LUO_WETDEP IS_BOOLEAN)
gc_pretty_print(VARIABLE FASTJX IS_BOOLEAN)
gc_pretty_print(VARIABLE KPPSA IS_BOOLEAN)
gc_pretty_print(VARIABLE JACOBIAN IS_BOOLEAN)
gc_pretty_print(VARIABLE MPI_LOAD_BALANCE IS_BOOLEAN)
