### 1. Basic statistics

- Genetic diversity (Ho, He) - `R`

```
# Clean environment space.
rm(list=ls())

# Set working directory.
setwd("/home/user/Desktop/Tutorial")

### Load libraries needed.
library("gplots")
library("vegan")
library("genepopedit")

### Load genotype data.
file_path_genotypes <- "./data/scallop/scallops_27pops_all2012-2016_genepop.gen"

# For dataset of <15,000 loci, use read.table().
# Use data.table() to load larger datasets.
GenePopData <- read.table(file_path_genotypes, sep="\t",quote="", stringsAsFactors=FALSE)

# Return population names
PopNames <- genepop_detective(GenePopData, variable="Pops")
PopNames

# Return population counts
PopCounts <- genepop_detective(GenePopData, variable="PopNum")
PopCounts

# Return sample IDs
SampleIDs <- genepop_detective(GenePopData, variable="Inds")
SampleIDs
length(SampleIDs)


#### Basic statistics.
library("adegenet")
library("pegas")
library("hierfstat")
library("pegas")

# Read in genotype data in "genpop" file format.
x <- read.genepop(file_path_genotypes, ncode=3, quiet=FALSE)

# Obtain summary statistics with adegenet().
# Such as: allelic frequencies, observed heterozygosities, genetic diversities per locus and population,
# mean observed heterozygosities, mean gene diversities within population Hs, Gene diversities overall Ht and corrected Htp, and Dst, Dstp.
# Fst and Fstp as well as Fis following Nei (1987) per locus and overall loci.
basicStats <- basic.stats(x)
basicStats

# Save results in a txt file.
write.table(basicStats$perloc, file="./analysis/01-basic-stats/Basic_stats_per_locus_scallops.txt",
            sep="\t", row.names=FALSE, col.names=TRUE, quote=FALSE)

# Other way to calculate summary statistics.
SumStats <- summary(x)
SumStats
names(SumStats)

# Make a barplot to assses whether Ho and He differ per locus.
barplot(SumStats$Hexp-SumStats$Hobs, main="Heterozygosity: expected-observed",
        ylab="Hexp - Hobs")
In R:
```
# Global Fst.
fstat(x, fstonly = TRUE)

# Fst by locus. Fst (pop/total), Fit (Ind/total), and Fis (ind/pop).
Fst(as.loci(x))

F_stats <- basic.stats(x, diploid = TRUE, digits = 2)
F_stats
names(F_stats)   
```
**Questions:**
- Are there loci that behave out of HWE? Which ones?
- Is the population structure among populations high or low?

