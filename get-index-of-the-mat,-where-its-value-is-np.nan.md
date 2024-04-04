```
mat1 = np.empty(shape = (3,3))
mat1[:] = None
mat1[0,0],mat1[0,1],mat1[0,2],mat1[1,0],mat1[1,1],mat1[1,2],mat1[2,0],mat1[2,1],mat1[2,2]= 24899.691,7611.222,np.nan,666,np.nan,77777,0,22109.420,9999
print(mat1)
```
<img width="299" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/65f0b3c0-0ae0-4986-8f6c-36746e9d4a20">

```
row,col = [],[]
for i in range(len(mat1)):
    for j in range(len(mat1)):
        if np.isnan(mat1[i][j]):
            row.append(i)
            col.append(j)
print(row)
print(col)

for i in range(len(row)):
    print(mat1[row[i],col[i]])
    mat1[row[i],col[i]] = 1
mat1
```
<img width="494" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/affadf00-c440-4e97-abfd-f1d7a36d8baf">
