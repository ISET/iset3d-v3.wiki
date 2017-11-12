
## Notes

### Relationship to RenderToolbox4

The RenderToolbox4 has much more generality, starting with its ability to use OBJ and MTL files.  These can be imported using the mexximp tools, and the parameters modified and through a range of values to create Conditions files and Mapping files.  These are written out to produce a sequence of PBRT or Mitsuba renderings.  That process is much more complicated and requires deeper understanding than this pbrt2ISET toolbox.

The simplifications are that we (a) begin with PBRT-V2 scene files, and (b) don't concern ourselves with the Conditions and Mappings, and (c) only use PBRT. 

We do plan to use RenderToolbox4 to produce PBRT example data sets that can be used here.

### PBRT V3

We plan to move to PBRT V3, but this will take a couple of months.

### Cloud computing

We are creating tools to do this processing in Alibaba-Cloud and Google-Cloud. That work is underway in the cloud branch of the RenderToolbox4 repository.  It will be extracted from there into a separate repository.
