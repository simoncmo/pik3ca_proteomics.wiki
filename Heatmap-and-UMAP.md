# Tutorial to use heatmap/UMAP
- to start using the function, source all files using
```R
## Source functions
walk(list.files('script/proteomics/src/', full.names = T), source)
```
# PANCAN
```R
# Step1: Make Plot object 
pancan_obj = MakeDataObj(protein_mtx_human, meta = meta, top_var = 0.8) %>% 
    MakeCluster(k=5) %>% 
    MakeUmap()
```
## Various heatmap
```R

MakeTopProHeatmap(pancan_obj, palette_list = palette_list_pancan, split_column = F,
                  anno_pch_cols = c('Histology', "Treatment"),
                  anno_regular = c("Institution","PIK3CA mutation","Passage (pro)", 'cluster'))
```
![image](https://user-images.githubusercontent.com/54045654/176001606-dd8c6e97-e1c0-4201-b8ad-2093d487a6ea.png)

```R
# Split by histology
MakeTopProHeatmap(pancan_obj, palette_list = palette_list_pancan, split_column_by = 'Histology')
```
![image](https://user-images.githubusercontent.com/54045654/176001702-573e4388-ae36-4e96-83a2-35368dfa68ef.png)


```R
# Split by cluster 
MakeTopProHeatmap(pancan_obj, palette_list = palette_list_pancan, split_column_by = 'cluster',
                  anno_pch_cols = c('Histology', "Treatment"),
                  anno_regular = c("Institution","PIK3CA mutation","Passage (pro)", 'cluster'))
```
![image](https://user-images.githubusercontent.com/54045654/176001783-a6de8bb6-4136-4f71-b400-1950b39370c4.png)

```R
# Split by mutation
MakeTopProHeatmap(pancan_obj, palette_list = palette_list_pancan, split_column_by = 'PIK3CA mutation',
                  anno_pch_cols = c('Histology', "Treatment"),
                  anno_regular = c("Institution","PIK3CA mutation","Passage (pro)", 'cluster'))
```
![image](https://user-images.githubusercontent.com/54045654/176001850-b5723fd3-59d2-49fe-bf3c-ffc60f625504.png)

## Individual Cancer Type
```R
### INdividual
## RCC 
obj_list[['RCC']] = MakeDataObj(protein_mtx_human, meta, histology = 'RCC') %>% MakeCluster(k=4) %>% MakeUmap
dir.create('figure/RCC/')
pdf('figure/RCC/Heatmap.pdf', width = 10, height = 10)
MakeTopProHeatmap(obj_list[['RCC']], palette_list = palette_list_pancan, split_column = F)
MakeTopProHeatmap(obj_list[['RCC']], palette_list = palette_list_pancan, split_column_by = 'PIK3CA mutation')
MakeTopProHeatmap(obj_list[['RCC']], palette_list = palette_list_pancan, split_column_by = 'cluster')
dev.off()
pdf('figure/RCC/Umap.pdf', width = 10, height = 10)
MakeMultipleDimPlot(obj_list[['RCC']], palette_list = palette_list_pancan, column_names = c('PIK3CA mutation','Treatment','cluster'))  
dev.off()
```

![image](https://user-images.githubusercontent.com/54045654/176002202-c5da1f4a-62f3-4a59-9967-4090e10c807c.png)
![image](https://user-images.githubusercontent.com/54045654/176002252-56e024c9-d287-4c3c-9f90-368a3cd3f538.png)

