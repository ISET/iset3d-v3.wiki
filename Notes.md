
## Notes

### Relationship to RenderToolbox4

The RenderToolbox4 has much more generality, starting with its ability to use OBJ and MTL files.  These can be imported using the mexximp tools, and the parameters modified and through a range of values to create Conditions files and Mapping files.  These are written out to produce a sequence of PBRT or Mitsuba renderings.  That process is much more complicated and requires deeper understanding than this pbrt2ISET toolbox.

The simplifications are that we (a) begin with PBRT-V2 scene files, and (b) don't concern ourselves with the Conditions and Mappings, and (c) only use PBRT. 

In the future, we plan to use the capabilities in RenderToolbox4 to convert Blender data into PBRT data sets.

### Relationships to ISETBIO

### Relationship to RemoteDataToolbox

Retroreflective calculation from Zhenyi Liu uses information from
[A retroreflective BRDF model based on prismatic sheeting and microfacet theory](https://www.sciencedirect.com/science/article/pii/S1524070318300018)

They appear to have an [ACM paper, too](https://dl.acm.org/citation.cfm?id=3095176)



