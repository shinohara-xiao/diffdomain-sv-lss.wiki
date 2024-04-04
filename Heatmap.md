## heatmap of different svtype and cell types
<img width="242" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/6c43506b-59f1-4067-a3a1-8e874d212728">

<img width="676" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/50cba587-4d7b-497c-ae19-b0fb64d27fa9">


```
data = np.array([
    [8,8,3,1,0,3],
    [6,2,5,6,0,1],
    [1,11,0,1,1,0],
    [9,8,2,1,4,0],
    [7,1,12,13,0,0],
    [0,1,0,2,2,0],
    [6,1,2,2,0,0],
    [7,2,6,4,1,1],
    [1,9,3,0,1,0],
    [40,10,1,3,4,14],
    [4,0,4,3,1,0,],
    [0,3,0,0,0,0]
])

row_sums = data.sum(axis = 1)
ratios = data / row_sums[:,np.newaxis]
ratios

plt.figure(figsize = (10,10))
ax = sns.heatmap(data,cmap ="YlOrBr", annot=False, fmt=".2f", square=True
            ,vmin = 0,vmax = 10)
# 不显示x，y坐标
ax.axis('off')
# 对齐颜色条和图形
cbar_ax = ax.figure.axes[-1]
cbar_ax.set_position([ax.get_position().x1 + 0.01, ax.get_position().y0, 0.03, ax.get_position().height])


plt.title('Num of Reorganzied TADs of each Subtypes and svtype')


plt.figure(figsize = (10,10))
ax = sns.heatmap(ratios,cmap ="YlOrBr", annot=False, fmt=".2f", square=True
            ,vmin = 0,vmax = 100)
# 不显示x，y坐标
ax.axis('off')
# 对齐颜色条和图形
cbar_ax = ax.figure.axes[-1]
cbar_ax.set_position([ax.get_position().x1 + 0.01, ax.get_position().y0, 0.03, ax.get_position().height])

plt.title('Percent(%) of Reorganzied TADs of each Subtypes and svtype')
```

# heatmap with txt file after fanc

see the file in the CODE: heatmao_with_txt_fanc.py

![image](https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/98e46c75-7124-4d03-9fd7-9840b1826438)


<img width="243" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/aaf9322f-2213-44d3-818b-2e7c7ea0adb1">
<img width="238" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/42caac08-f9fe-4a24-aa4d-c2190ee767b4">

