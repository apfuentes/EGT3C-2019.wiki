In `R`:
```
### Calculate Pairwise FST
pwFST <- genet.dist(x, method = "WC84")  # Be patient, this step takes a few min

pwFST_mt <- as.matrix(pwFST)

class(pwFST_mt)
row.names(pwFST_mt)
colnames(pwFST_mt)

# Clean population names up.
row.names(pwFST_mt) <-gsub("_.*","", row.names(pwFST_mt))
colnames(pwFST_mt) <-gsub("_.*","", colnames(pwFST_mt))

row.names(pwFST_mt)
colnames(pwFST_mt)

# Verify columns and rows of the matrix are the same.
all.equal(row.names(pwFST_mt), colnames(pwFST_mt))


### Generate heatmap to visualize the pair-wise Fst matrix.

# Load libraries.
library("ggplot2")
library("reshape")

# Convert the distance matrix to data.frame.
pwFST_dist <- melt(pwFST_mt)
head(pwFST_dist)

# Set the order of rows/columns to follow geographic location.
pwFST_dist$Var1 <- factor(pwFST_dist$Var1, levels = c("MDA", "LIS", "NGB", "GMO", "GEO", "GMI", "PSB", "BFU", "BFS", "BOF", "BFA", "SSG", "SSB", "SFA", "CHE", "SSW", "SSM", "SSQ", "CDB", "SAB", "AIG", "MGD", "NTS", "STB", "LTB", "BON", "CRQ"))
pwFST_dist$Var2 <- factor(pwFST_dist$Var2, levels = c("MDA", "LIS", "NGB", "GMO", "GEO", "GMI", "PSB", "BFU", "BFS", "BOF", "BFA", "SSG", "SSB", "SFA", "CHE", "SSW", "SSM", "SSQ", "CDB", "SAB", "AIG", "MGD", "NTS", "STB", "LTB", "BON", "CRQ"))

# Set up heatmap plot
#pdf("heatmap.pdf")
heatmap_plot <- ggplot(pwFST_dist, aes(Var1, Var2)) + geom_tile(aes(fill=value))
heatmap_plot
#dev.off()
```
**Challenge:**
- Change population order to `c("MDA", "LIS", "NGB", "GMO", "GEO", "GMI", "PSB", "BFU", "BFS", "BOF", "BFA", "SSG", "SSB", "SFA", "CHE", "SSW", "SSM", "SSQ", "CDB", "SAB", "AIG", "MGD", "NTS", "STB", "LTB", "BON", "CRQ")`
- Change heatmap color to a diverging color scheme using the R package `RColorBrewer`
