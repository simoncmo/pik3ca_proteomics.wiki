# Tutorial to use heatmap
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
