# r-depmapanalysis review

## DESCRIPTION

ok

## NAMESPACE

* List of exported functions

```
export(DepMapCodependencies)
export(DepMapCopyNumber)
export(DepMapExpression)
export(DepMapFusion)
export(DepMapGeneEffect)
export(DepMapMicroRNA)
export(DepMapMutation)
export(DepMapProteomics)
export(findBiomarkers)
export(humanize)
export(plotGeneEffect)
export(plotGeneEffectVsExpression)
export(plotTopGeneEffectPerCell)
export(plotTopGeneEffectPerGroup)
export(predictSensitivity)
export(selectCells)
```
* List of exported classes

`exportClasses(DepMapCodependencies)`
--> inherits DFrame
  --> has custom validity

`exportClasses(DepMapCopyNumber)`
--> inherits SummarizedExperiment
  --> has validity (log2CopyNumber)


## IMP
`exportClasses(DepMapExpression)`
--> inherits SummarizedExperiment
  --> has validity (log2Tpm)

## TODO - Rename to Fusions
`exportClasses(DepMapFusion)`
--> inherits DFrame
  --> has custom validity

## IMP
`exportClasses(DepMapGeneEffect)`
--> inherits SummarizedExperiment
  --> has custom validity (effect)
    --> metadata has libraryType - crispr or rna-i
       --> crispr has 3 columns
       --> rnai has 10 columns


## TODO - Remove this for now in the develop branch
`exportClasses(DepMapMicroRNA)`
--> inherits from RangedSummarizedExperiment
    --> rows have to be genomic ranges here* since it's a
    	RangedSummarizedExperiment object
	--> microRNAs are in the rows here.
	    --> has custom validity,but doesn't check if rows are
                ranges

## IMP
`exportClasses(DepMapMutation)`
--> inherits from DFrame
    --> has custom validity of 32 columns (are all of them needed)?


`exportClasses(DepMapProteomics)`
--> inherits from SummarizedExperiment
    --> validates SE object

* List of methods 

```
exportMethods(DepMapCodependencies)
exportMethods(findBiomarkers)
exportMethods(humanize)
exportMethods(plotGeneEffect)
exportMethods(plotGeneEffectVsExpression)
exportMethods(plotTopGeneEffectPerCell)
exportMethods(plotTopGeneEffectPerGroup)
exportMethods(selectCells)
exportMethods(show)
```

* Replace !! operation with `{{ var }}` calls in `r-acidplots`

refer: ggplot2 book "indirectly referring to variables"

`importFrom(AcidPlots,"!!")`


## NEWS.md

Looks good!

## Vignettes

Package needs a vignette to inform users how it should be used.


## TODO August 3rd:

- Send Mike the Review + links

- Remove MicroRNA

- How do we do the transcript level data vs Gene Expression Data

- Look at 'dm'Expesssion, or dmFusion

```    
DepMapExpression <- # nolint
    function(dataset) {
        ## FIXME Rethink this approach.
        ## FIXME Yeah consider replacing all instances of makeCcleSE with
        ## a new approach in the package.
```

- .importBroadSE




- Clean up https://github.com/acidgenomics/r-acidplots/blob/main/R/plotHeatmap-methods.R
