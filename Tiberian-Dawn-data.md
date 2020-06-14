# Layout

## Unit IDs
[defines.h](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/DEFINES.H)

```
typedef enum UnitType : char{
	UNIT_NONE=-1,
	UNIT_HTANK,					// Heavy tank (Mammoth).
	UNIT_MTANK,					// Medium tank (M1).
	UNIT_LTANK,					// Light tank ('Bradly').
	UNIT_STANK,					// Stealth tank (Romulan).
	UNIT_FTANK,					// Flame thrower tank.
	UNIT_VICE,					// Visceroid
...
```
## Data
Each data class is instanced as a (static) global variable in the *data.cpp files, one after the other.

```
static UnitTypeClass const UnitVisceroid(
	UNIT_VICE,
	TXT_VISCEROID,	// NAME:			Text name of this unit type.
	"VICE",		// NAME:			Text name of this unit type.
	ANIM_NAPALM2,	// EXPLOSION:	Type of explosion when destroyed.
	99,		// Build level.
...
```
## Pointer
Then below the instances, but not at the bottom of the *data.cpp, there's an array of pointers for each unit. This must match the order of the enum in defines.h

```
UnitTypeClass const * const UnitTypeClass::Pointers[UNIT_COUNT] = {
	&UnitHTank,			//	UNIT_HTANK
	&UnitMTank,			//	UNIT_MTANK
	&UnitLTank,			//	UNIT_LTANK
	&UnitSTank,			//	UNIT_STANK
	&UnitFTank,			//	UNIT_FTANK
	&UnitVisceroid,	// UNIT_VICE
...
```

# Items of interest

aircraft
[aadata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/AADATA.CPP)

building
[bdata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/BDATA.CPP)

unit
[udata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/UDATA.CPP)

infantry
[idata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/IDATA.CPP)

bullet
[bbdata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/BBDATA.CPP)

house (GDI,NOD...)
[hdata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/HDATA.CPP)

animation
[adata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/ADATA.CPP)

overlay (walls, tiberium...)
[odata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/ODATA.CPP)

smudge
[sdata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/SDATA.CPP)

terrain (trees,rocks...)
[tdata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/TDATA.CPP)

template (cell?)
[cdata.cpp](https://github.com/electronicarts/CnC_Remastered_Collection/blob/master/TIBERIANDAWN/CDATA.CPP)
