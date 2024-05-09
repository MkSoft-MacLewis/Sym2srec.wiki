# Sym2srec

**Sym2srec** is a CLI program that copies both sections "*.symtab*" and 
"*.strtab*" of an executable file into loadable segments of a new executable 
file. The goal is to allow an external program to run in main memory (dynamic 
loading). 

The software uses a destination address and an **ELF32** file (.elf) as inputs. 
It produces an **S-Record** file (.srec) as output. A hash table 
([.gnu hash](https://flapenguin.me/elf-dt-gnu-hash)) is also produced and copied 
into the S-Record file to accelerate symbol relocations.

### Definitions

A **symbol** is a unique identifier used to represent various entities in a 
program, such as functions, variables, and objects.

Symbol **resolution** is the process of determining the exact location of a 
symbol in memory. There are two types of symbol resolution:

- *Static resolution*: This occurs during compile-time, where the compiler can 
  determine the exact address of a symbol. Static symbols are typically local 
  variables or functions within a single compilation unit.


- *Dynamic resolution*: This occurs during run-time, where the linker cannot 
  determine the exact address of a symbol until the program is executing. 
  Dynamic symbols are typically global variables or functions that are shared 
  across multiple compilation units.

Symbol *relocation* is the process of adjusting the address of a symbol so that 
it can be correctly referenced in memory.

Loading is the process of copying a program from secondary storage into main 
memory.

Dynamic loaders use *resolutions* and *relocations* to allow an external program 
to run into main memory.

### Usage and Command Line

**Sym2srec** can be run from the command line interface with the following 
command:

>**sym2srec**  $(**BUILD_ARTIFACT_NAME**).**elf** $(**OUTPUT_ARTIFACT_NAME**).
**srec** $(**SYMBOL_BASE_ADDR**)

Options are:

>**$(BUILD_ARTIFACT_NAME).elf**: executable file containing the 
symbols to export to the srec file. Format of file is 32bits.

>**$(OUTPUT_ARTIFACT_NAME).srec**: S-Record file to create.

>**$(SYMBOL_BASE_ADDR)**: base address where symbols should be copied. Format 
is 8 digits and 4 bytes alignment (ex: 0x002C0000). 

Example:

>**sym2srec**  myApps.elf ../build/myApps.srec 0x002C0000

Before running the command, the executable file may be strip with the following 
command:

>**strip** --discard-all --strip-debug  $(**STRIP_ARTIFACT_NAME**).**elf**

This command removes all non-global and debug symbols from the artefact.
Strip is a GNU Development Tools, it can be found in the GNU Development 
Toolchain (arm-none-eabi-strip, ...).

### S-Record description

**Sym2srec** parse *$(BUILD_ARTIFACT_NAME).elf* file and do the followings 
actions:

- Build a hash table (*.gnuhash*) using *.symtab* and *.strtab* sections.
- Build a **SymbolsAreaHeader_t** header using *.symtab*, *.strtab*
  and *.gnuhash* then copy it to S-Record file.
- Copy all loadable segments from the ELF32 file to the S-Record file. 
- Copy *.symtab* and *.strtab* sections to a loadable segment of the S-Record
  file.
- Copy the *.gnuhash* hash table to a loadable segment of the S-Record file. 

The image below describes the S-Record partitionning: 

[[https://github.com/MkSoft-MacLewis/Sym2srec/blob/master/sym2srec/img/sym2srec_partitionning.jpg|alt=SYM2SREC_PARTITIONNING]]

The **SymbolsAreaHeader_t** structure is load at address $(**SYMBOL_BASE_ADDR**)
.

Segments *.symtab*, *.strtab* and *.gnuhash* are copied next to the 
**SymbolsAreaHeader_t** structure at address *symtabBaseAddr*, *strtabBaseAddr* 
and *gnuHashBaseAddr*.

### Symbol Resolutions

When an external program is load into main memory, symbol resolutions and 
relocations may occur. This paragraph describes the protocol used by the dynamic 
loader to resolve the address of a symbol named "**p_symbolName**".

First, the dynamic loader must retrieve the **SymbolsAreaHeader_t** header.
This structure is described below:

```
struct SymbolsAreaHeader_t
{
   uint32_t  magicNumber;                    /*!< Magic Number (0x53594D42). */`
   uint32_t  headerSize;                     /*!< Number of bytes in this header (40 bytes). */`
   uint32_t  padding;                        /*!< Padding (0xFFFFFFFF). */
   uint32_t  version;                        /*!< Version de l'entête (0x00000001) */
   uint32_t* symtabBaseAddr;                 /*!< Address of the symbol table (32bits pointer). */
   uint32_t  symtabSize;                     /*!< Number of bytes used by the symbol table. */
   uint32_t* strtabBaseAddr;                 /*!< Address of the string table (32bits pointer). */
   uint32_t  strtabSize;                     /*!< Number of bytes used by the string table. */
   uint32_t* gnuhashBaseAddr;                /*!< Adress of the GNU Hash table (32bits pointer). */
   uint32_t  gnuhashSize;                    /*!< Number of bytes used by the GNU Hash table. */
};
```

The following instruction can be use to load the address 
$(**SYMBOL_BASE_ADDR**)=0x002C0000 into the variable l_header:

```
SymbolsAreaHeader_t* l_header = ( SymbolsAreaHeader_t* ) 0x002C0000;
````

To facilitate the search for a symbol in an effective way, **sym2srec** have 
stored all of them into a big hash table. Th external loader need to declare the 
following structure to find a symbol.

```
struct ELF32GNUHashTable_t
{
    uint32_t  nbuckets;                      /*!< Number of bucket in the hash table. */
    uint32_t  symbolsOffset;                 /*!< Index of the first non-local symbol in the hash table. */
    uint32_t  bloomFilterSize;               /*!< Bloom filter size (in 32bits word). */
    uint32_t  bloomFilterShift;              /*!< Bloom filter shift. */
    uint32_t* bloomAddr;                     /*!< Address of the bloom filter. */
    uint32_t* bucketsAddr;                   /*!< Address of the first bucket. */
    uint32_t* hashValuesAddr;                /*!< Address of the hash value. */
};
```

This structure is initialized using addresses stored in the 
**SymbolsAreaHeader_t** structure:

```
l_hashTable.nbuckets         =  l_header->gnuhashBaseAddr [ 0 ];
l_hashTable.symbolsOffset    =  l_header->gnuhashBaseAddr [ 1 ];
l_hashTable.bloomFilterSize  =  l_header->gnuhashBaseAddr [ 2 ];
l_hashTable.bloomFilterShift =  l_header->gnuhashBaseAddr [ 3 ];
l_hashTable.bloomAddr        = &l_header->gnuhashBaseAddr [ 4 ];
l_hashTable.bucketsAddr      = &l_header->gnuhashBaseAddr [ 4 + l_hashTable.bloomFilterSize ];
l_hashTable.hashValuesAddr   = &l_header->gnuhashBaseAddr [ 4 + l_hashTable.bloomFilterSize + l_hashTable.nbuckets ];
```

The following step consists to determine if the symbol name exist into the hash
table or not. To do this, we'll use a **bloom filter**.

A **bloom filter** is a data structure which have the ability to tell if an element 
is a member of a set. False positive matches are possible, but false negatives 
are not. For our case, the *bloom filter* tell if the searched symbol is 
possibly in the hash table or definitely not. 

To query the bloom filter, the dynamic loader need to compute the hash value
of the symbol searched:

```
static uint32_t loader_elf32_getGnuHash ( uint8_t* p_symbolName )
{
   uint32_t l_hash = 5381;
   uint8_t l_character = ( T_uint8 ) *p_symbolName;

   for ( ; l_character != '\0'; l_character = ( uint8_t ) *p_symbolName )
   {
      l_hash = ( l_hash * 33 ) + l_character;
      p_symbolName++;
   }

   return ( l_hash );
}
```

Then, it query the bloom filter with the following algorithm:

```

uint32_t l_bloomFilterMask, l_bloomFilterIndex;

/* Number of bits in a bloom filter word */
#define K_BLOOM_FILTER_NUMBER_OF_BITS 32

/* Compute bloom filter mask */
l_bloomFilterMask = ( T_uint32 ) ( 1 << ( l_hash % K_BLOOM_FILTER_NUMBER_OF_BITS ) ) |
                    ( T_uint32 ) ( 1 << ( ( l_hash >> l_hashTable.bloomShift ) % K_BLOOM_FILTER_NUMBER_OF_BITS ) );

/* Compute bloom filter index for the searched symbol */
l_bloomFilterIndex = ( ( l_hash / K_BLOOM_FILTER_NUMBER_OF_BITS ) & ( l_hashTable.bloomFilterSize - 1 ) );

/* Test if the symbol exists in the hash table */
if ( ( l_hashTable.bloom [ l_bloomFilterIndex ] & l_mask ) == l_bloomFilterMask )
{
    /* If true, scan the bucket where the symbol is stored ... */
}

else
{
   /* The symbol doesn't exist is the hash table */
   /* Relocation failed. */
}

```

Once, the operation is done, the dynamic loader must scan the bucket where the
symbol "**p_symbolName**" may be stored:

```

uint32_t l_result = 0;
uint32_t l_symbolHash = 0, l_symbolIndex; 

/* Declare a symbol entry pointer */
ELF32SymbolTableEntry_t* l_symbolEntry = NULL;

/* Read index of the first symbol in the corresponding bucket entry */
l_symbolIndex = l_hashTable.buckets [ l_hash % l_hashTable.nbuckets ];

/* If index is valid (not local) */
if ( l_symbolIndex >= l_hashTable.symbolsOffset )
{
   /* Search symbol in the hash table bucket */
   while ( ( ( l_symbolHash & 0x1 ) == 0 ) && ( l_result == 0 ) )
   {
      /* Read address of the current symbol in the bucket */
      l_symbolEntry = ( ELF32SymbolTableEntry_t* ) ( ( uint8_t* ) l_header->symtabBaseAddr + ( uint32_t ) ( l_symbolIndex * sizeof ( ELF32SymbolTableEntry_t ) ) );
		
      /* Read hash value of the current symbol */
      l_symbolHash = l_hashTable.hashValues [ l_symbolIndex - l_hashTable.symoffset ];
      
      /* Test if both hash value match */
      if ( ( l_symbolHash | 0x1 ) == ( l_hash | 0x1 ) )
      {
         /* Test is both string match */
         if ( strcmp ( p_symbolName, ( uint8_t* ) l_header->strtabBaseAddr + l_symbolEntry->stName ) == 0 )
         {
            /* Well done ! Symbol has been found. */
            /* It's attributes are stored in l_symbolEntry pointer. */ 
            l_result = 1;
         }     		 
      }
 
      /* Process new symbol */
      l_symbolIndex++;
   }
}
```

If the symbol is known, the **ELF32SymbolTableEntry_t** structure can be used by
the dynamic loader to get all attributes of the symbol and achieve relocation. 
This structure is normalized and comes from the Executable and Linking Format 
(ELF) Specification:

```
struct ELF32SymbolTableEntry_t
{
   uint32_t  stName;                      /*!< This member holds an index into the object file's symbol string table */
   uint32_t* stValue;                     /*!< This member gives the value of the associated symbol. */
   uint32_t  stSize;                      /*!< This member holds the size of the associated symbol.
   uint8_t   stInfo;                      /*!< This member specifies the symbol's type and binding attributes). */
   uint8_t   stOther;                     /*!< This member currently holds 0 and has no defined meaning. */
   uint16_t  stShndx;                     /*!< This member holds the relevant section header table index. */
};
 
```

Unfortunately, this wiki will not cover this subject. The following 
[link](https://mcuoneclipse.com/2021/06/05/position-independent-code-with-gcc-for-arm-cortex-m/)
can be used to learn more about relocation and Position Independant Code (PIC).

### Sources

Symbol resolution mechanisms, bloom filter mechanisms and symbol lookup in the 
hash table are described with more precision in the sites listed below:

- [https://flapenguin.me/elf-dt-hash](https://flapenguin.me/elf-dt-hash)
- [https://flapenguin.me/elf-dt-gnu-hash](https://flapenguin.me/elf-dt-gnu-hash)
- [https://blogs.oracle.com/solaris/post/gnu-hash-elf-sections](https://blogs.oracle.com/solaris/post/gnu-hash-elf-sections)
- [https://mcuoneclipse.com/2021/06/05/position-independent-code-with-gcc-for-arm-cortex-m/](https://mcuoneclipse.com/2021/06/05/position-independent-code-with-gcc-for-arm-cortex-m/)
- [https://devcodef1.com/news/1166548/compile-time-symbol-resolution](https://devcodef1.com/news/1166548/compile-time-symbol-resolution)


