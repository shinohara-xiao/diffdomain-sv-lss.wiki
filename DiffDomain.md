Welcome to the diffdomain-sv-lss wiki!

# DiffDomain-multile
`cd 172.25.49.139:~diffDomain/diffdomain-py3`

```
# 后缀为nona为删除缺失值的文件
python diffdomain-py3/diffdomains.py dvsd multiple \
/lanec2_home/zhangx/data/GSE63525_GM12878_insitu_primary+replicate_combined.hic \
/lanec2_home/zhangx/data/GSE63525_K562_combined.hic \
/lanec1_home/data/tads/ArrowheadDomainlist/ArrowHead_GM12878_primary+replicate.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/GM12878_vs_K562_25000.txt \
--reso 25000
```

```
python diffdomain-py3/diffdomains.py dvsd multiple \
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/NHA_vs_DIPG007_25000.txt \
--reso 25000 
```

```
python diffdomain-py3/diffdomains.py dvsd multiple \
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/NHA_vs_DIPGXIII_25000.txt \
--reso 25000 
```

# DiffDomain-sv
`cd 172.25.49.139:~diffDomain/diffdomain-py3`

```
# 后缀为nona为删除缺失值的文件
python diffdomains_sv.py dvsd multiple \
/lanec2_home/zhangx/data/GSE63525_GM12878_insitu_primary+replicate_combined.hic \
/lanec2_home/zhangx/data/GSE63525_K562_combined.hic \
/lanec1_home/data/tads/ArrowheadDomainlist/ArrowHead_GM12878_primary+replicate.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/GM12878_vs_K562_25000_to1.txt \
--reso 25000
```

```
python diffdomains_sv.py dvsd multiple \
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/NHA_vs_DIPG007_25000_to1.txt \
--reso 25000 
```

```
python diffdomains_sv.py dvsd multiple \
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/NHA_vs_DIPGXIII_25000_to1.txt \
--reso 25000 
```

# DiffDomain-SV-LSS
`cd 172.25.49.139:~diffDomain/diffdomain-py3`
`utils-lss.py` + `diffdomains_sv_lss.py`

```
conda activate diffdomain

python diffdomains_sv_lss.py dvsd multiple \
/lanec1_home/data/GSE63525_cell2014/GSE63525_GM12878_insitu_combined.hic \ 
/lanec1_home/data/GSE63525_cell2014/GSE63525_K562_combined.hic \
/lanec1_home/data/tads/ArrowheadDomainlist/GSE63525_GM12878_primary+replicate_Arrowhead_domainlist.txt \
--ofile /lanec3_home/zhangx/diffDomain/data/GM12878_vs_K562_25000_LSS_SV.txt \
--reso 25000 
```

```
python diffdomains_sv_lss.py dvsd multiple /lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic /lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic /lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed --ofile /lanec3_home/zhangx/diffDomain/data/NHA_vs_DIPGXIII_25000_lss_sv.txt --reso 25000
```

```
python diffdomains_sv_lss.py dvsd multiple /lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic /lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic /lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed --ofile /lanec3_home/zhangx/diffDomain/data/NHA_vs_DIPGXIII_25000_lss_sv.txt --reso 25000
```



# ADDBH-R
```
library(dplyr)

ADDBH <- function(filename)
{
  path = '/lanec2_home/zhangx/DiffCompare/result/'
  tads <- read.table(paste(path,filename,'.txt',sep = ''),header = FALSE,skip=25,fill = TRUE,sep = '\t')
  tads = rename(tads,chr = V1,start = V2,end = V3,region = V4,lambdan = V5,pvalue = V6,nd = V7)
  tads$BH <-p.adjust(tads$pvalue,method  = 'BH')
  write.table(tads,paste(path,filename,'_BH.txt',sep = ''),sep = '\t')
}

ADDBH('NHA_vs_DIPGXIII_10000')
ADDBH('GM12878_vs_K562_10000_f1b5')
ADDBH('NHA_vs_DIPG007_10000')

ADDBH('GM12878_vs_IMR90_25000')
ADDBH('HMEC_vs_NHEK_25000')
ADDBH('GM12878_vs_K562_25000')
ADDBH('NHA_vs_DIPG007_25000')
ADDBH('NHA_vs_DIPGXIII_25000')

ADDBH('GM12878_vs_K562_25000_to1')
ADDBH('NHA_vs_DIPG007_25000_to1')
ADDBH('NHA_vs_DIPGXIII_25000_to1')
```

# bed and bigbed file
### retads
```
change = 'to1'
dataset = 'GM12878_vs_K562'
#dataset = 'NHA_vs_DIPG007'
#dataset = 'NHA_vs_DIPGXIII'

filename = f'/lanec2_home/zhangx/DiffCompare/result/{dataset}_10000_{change}_BH.txt'
data = pd.read_table(filename)
retads = data[data['BH'] <= 0.05][['chr','start','end']]
retads['chr'] = [_.replace( _, 'chr'+_) for _ in retads['chr']] 
retads.to_csv(f'/lanec2_home/zhangx/svs/retads/{dataset}_10000_{change}.bed',header = None,index = False,sep = '\t')
```

### SORT
```
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_to1.bed > /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_to1_sort.bed
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5.bed > /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5_sort.bed

sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_to1.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_to1_sort.bed
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5_sort.bed

sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_to1.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_to1_sort.bed
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5_sort.bed
```

### to bigbed
```
# to bigbed
./bedToBigBed \
/lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5_sort.bed \
hg19.chrom.sizes \
/lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5.bb
```

```
./bedToBigBed \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5_sort.bed \
hg38.chrom.sizes \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5.bb
```

```
./bedToBigBed \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5_sort.bed \
hg38.chrom.sizes \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5.bb
```
`scp zhangx@172.25.49.139:/lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5.bb /Users/shinohara_xiao/Documents/Nucle/`

# matrix find no.nan
```
mat1 = np.empty(shape = (3,3))
mat1[:] = None
mat1[0,0],mat1[0,1],mat1[0,2],mat1[1,0],mat1[1,1],mat1[1,2],mat1[2,0],mat1[2,1],mat1[2,2]= 24899.691,7611.222,np.nan,666,np.nan,77777,0,22109.420,9999
print(mat1)
```
<img width="278" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/a9d230fd-c54b-46c4-bea3-293db51978ac">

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
<img width="487" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/997e81b4-cc4b-4c93-8b97-57f56f620b8d">

