# Main Blocks

## Content Production (Creating Objects)
Here are a few examples, followed by a rough flowchart.

```r
dfs_iris1  <- dfSummary(iris)
dfs_iris2  <- stby(iris, iris$Species, dfSummary)
descr_iris <- iris %>% group_by(Species) %>% descr()
```  
![Object Creation Flowchart](https://i.imgur.com/Mari4eT.png)
<br/>
If you're thinking "hmmm that looks kinda messy", well, I can't disagree. If I were to redo everything from scratch, surely things would look different. And for now nothing is off the table. If a complete redesign is what it takes and there's enough brain and finger power available, maybe wiping the slate clean is the proper way to go. Advantages of S4 over S3 should also be discussed.

For more details, see [this image](https://i.imgur.com/jAGVljy.png). I know, it's not the prettiest. I did this rather quickly. 


### Core Functions

### Graphical Elements

### Metadata

## Content Rendering (Printing Objects)

